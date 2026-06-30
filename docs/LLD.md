# Low-Level Design (LLD) - Kite P&L Tracker

## 1. Database Schema Design (PostgreSQL)

The relational schema is optimized to store raw transactions (buys/sells) and map them to calculated realized trades to track historic and current P&L.

```mermaid
erDiagram
    USERS ||--o{ TRANSACTIONS : owns
    USERS ||--o{ TRADES : has
    TRANSACTIONS ||--o{ TRADE_ALLOCATIONS : splits
    TRADES ||--o{ TRADE_ALLOCATIONS : maps
```

### 1.1 `users` Table
Stores user credentials and profile details.
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

### 1.2 `transactions` Table
Stores raw executions parsed from the Zerodha Kite Tradebook CSV.
```sql
CREATE TYPE transaction_type AS ENUM ('BUY', 'SELL');

CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    symbol VARCHAR(50) NOT NULL,            -- e.g., 'RELIANCE', 'NIFTY26JUL22000CE'
    isin VARCHAR(50),                       -- International Securities Identification Number
    exchange VARCHAR(10) NOT NULL,          -- e.g., 'NSE', 'BSE', 'NFO'
    action transaction_type NOT NULL,       -- BUY or SELL
    quantity INT NOT NULL,                  -- Number of shares/lots
    price DECIMAL(15, 4) NOT NULL,          -- Price per share
    execution_time TIMESTAMP WITH TIME ZONE NOT NULL, -- Date and time of trade
    trade_id VARCHAR(100),                  -- Kite unique trade ID (if available)
    brokerage DECIMAL(10, 4) DEFAULT 0,
    stt DECIMAL(10, 4) DEFAULT 0,
    gst DECIMAL(10, 4) DEFAULT 0,
    stamp_duty DECIMAL(10, 4) DEFAULT 0,
    exchange_charges DECIMAL(10, 4) DEFAULT 0,
    sebi_charges DECIMAL(10, 4) DEFAULT 0,
    total_charges DECIMAL(10, 4) DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_transactions_user_symbol ON transactions(user_id, symbol);
CREATE INDEX idx_transactions_time ON transactions(execution_time);
```

### 1.3 `trades` Table
Stores realized closed trades computed from transactions using the FIFO matching engine.
```sql
CREATE TABLE trades (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    symbol VARCHAR(50) NOT NULL,
    quantity INT NOT NULL,
    buy_price DECIMAL(15, 4) NOT NULL,
    sell_price DECIMAL(15, 4) NOT NULL,
    realized_pnl DECIMAL(15, 4) NOT NULL,   -- (Sell Price - Buy Price) * Quantity
    charges DECIMAL(15, 4) NOT NULL,       -- Sum of STT, brokerage, GST, etc. for this trade
    net_pnl DECIMAL(15, 4) NOT NULL,        -- realized_pnl - charges
    buy_time TIMESTAMP WITH TIME ZONE NOT NULL,
    sell_time TIMESTAMP WITH TIME ZONE NOT NULL,
    duration_days INT NOT NULL,             -- holding period in days
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_trades_user_symbol ON trades(user_id, symbol);
CREATE INDEX idx_trades_sell_time ON trades(sell_time);
```

---

## 2. FIFO P&L Calculation Engine

The realized P&L is calculated using the First-In, First-Out (FIFO) algorithm. When a SELL transaction occurs, it matches against the oldest unclosed BUY transactions for that symbol.

### 2.1 FIFO Matching Algorithm (Pseudo-code)
```go
func CalculateRealizedTrades(user_id UUID, symbol string, txs []Transaction) []Trade {
    // Sort transactions by execution_time ascending
    Sort(txs)
    
    var buyQueue []Transaction
    var realizedTrades []Trade
    
    for _, tx := range txs {
        if tx.Action == "BUY" {
            buyQueue = append(buyQueue, tx)
        } else if tx.Action == "SELL" {
            sellQty := tx.Quantity
            for sellQty > 0 && len(buyQueue) > 0 {
                oldestBuy := &buyQueue[0]
                
                // Determine matched quantity
                matchedQty := min(sellQty, oldestBuy.Quantity)
                
                // Calculate P&L and charges proportionately
                pnl := (tx.Price - oldestBuy.Price) * float64(matchedQty)
                proportionalCharges := (oldestBuy.TotalCharges * (float64(matchedQty) / float64(oldestBuy.Quantity))) + 
                                       (tx.TotalCharges * (float64(matchedQty) / float64(tx.Quantity)))
                
                realizedTrades = append(realizedTrades, Trade{
                    UserID:       user_id,
                    Symbol:       symbol,
                    Quantity:     matchedQty,
                    BuyPrice:     oldestBuy.Price,
                    SellPrice:    tx.Price,
                    RealizedPnL:  pnl,
                    Charges:      proportionalCharges,
                    NetPnL:       pnl - proportionalCharges,
                    BuyTime:      oldestBuy.ExecutionTime,
                    SellTime:     tx.ExecutionTime,
                    DurationDays: DaysBetween(oldestBuy.ExecutionTime, tx.ExecutionTime),
                })
                
                // Subtract matched quantity from queue
                sellQty -= matchedQty
                oldestBuy.Quantity -= matchedQty
                
                if oldestBuy.Quantity == 0 {
                    buyQueue = buyQueue[1:] // pop
                }
            }
        }
    }
    return realizedTrades
}
```

---

## 3. Tax and Brokerage Calculations (India - Zerodha standard)
The system calculates charges automatically for each transaction based on trade classification.

* **Equity Delivery**:
  * Brokerage: ₹0
  * STT: 0.1% on buy and sell sides
  * Transaction Charge: 0.00345% on buy and sell sides
  * GST: 18% of (Brokerage + Transaction Charge)
  * SEBI Charges: 0.0001% (₹10 / Crore) on buy and sell sides
  * Stamp Duty: 0.015% on buy side only
* **Equity Intraday**:
  * Brokerage: Flat ₹20 or 0.03% (whichever is lower) per executed order
  * STT: 0.025% on sell side only
  * Transaction Charge: 0.00345% on buy and sell sides
  * GST: 18% of (Brokerage + Transaction Charge)
  * SEBI Charges: 0.0001% on buy and sell sides
  * Stamp Duty: 0.003% on buy side only

---

## 4. API Endpoints Contract

### 4.1 Authentication
* `POST /api/auth/register` - Register new user
* `POST /api/auth/login` - Login and receive HttpOnly cookie + user object
* `POST /api/auth/logout` - Invalidate session

### 4.2 Portfolio & Analytics
* `GET /api/portfolio/summary` - Returns summary metrics (Total Investment, Realized P&L, Net P&L, Win Rate, Total Charges).
* `GET /api/portfolio/trades` - Returns list of closed realized trades (paginated, with search and filters).
* `GET /api/portfolio/daily-pnl` - Returns date-wise aggregated P&L data for calendar charts.
* `POST /api/tradebook/upload` - Upload Kite Tradebook CSV.
* `POST /api/tradebook/reset` - Clear all trade data for the user.

---

## 5. Demo Data Schema (JSON Payload)
This represents the seed data structure injected into the database during bootstrapping to showcase the dashboard capabilities.

```json
[
  {
    "symbol": "RELIANCE",
    "exchange": "NSE",
    "action": "BUY",
    "quantity": 100,
    "price": 2450.50,
    "execution_time": "2026-06-01T09:30:00+05:30"
  },
  {
    "symbol": "RELIANCE",
    "exchange": "NSE",
    "action": "SELL",
    "quantity": 100,
    "price": 2525.00,
    "execution_time": "2026-06-05T15:15:00+05:30"
  },
  {
    "symbol": "TCS",
    "exchange": "NSE",
    "action": "BUY",
    "quantity": 50,
    "price": 3200.00,
    "execution_time": "2026-06-10T10:00:00+05:30"
  },
  {
    "symbol": "TCS",
    "exchange": "NSE",
    "action": "SELL",
    "quantity": 50,
    "price": 3150.00,
    "execution_time": "2026-06-12T11:30:00+05:30"
  },
  {
    "symbol": "INFY",
    "exchange": "NSE",
    "action": "BUY",
    "quantity": 200,
    "price": 1500.00,
    "execution_time": "2026-06-15T09:20:00+05:30"
  },
  {
    "symbol": "INFY",
    "exchange": "NSE",
    "action": "SELL",
    "quantity": 150,
    "price": 1560.00,
    "execution_time": "2026-06-20T14:45:00+05:30"
  }
]
```
The parsing engine processes this demo data, calculates charges, runs the FIFO logic, and updates the db so the frontend displays computed metrics immediately on load.
