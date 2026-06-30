# High-Level Design (HLD) - Kite P&L Tracker

## 1. Document Overview
This document defines the High-Level Design (HLD) for the **Kite P&L Tracker**, a production-grade portfolio management and tax/brokerage audit application. It tracks equity, F&O, commodity, and currency trades by parsing Zerodha Kite tradebooks or utilizing API connections.

---

## 2. System Architecture
The application follows a standard **Client-Server Architecture** to decouple the user interface from the heavy tax and P&L calculation engines.

```mermaid
graph TD
    Client[React Frontend / Vite + Tailwind] <-->|HTTPS / JSON / JWT| API[Go API Server]
    API <-->|Go PGX Pool| DB[(PostgreSQL Database)]
    API -->|Ingests| CSV[Kite Tradebook CSV]
```

### 2.1 Technology Stack
* **Frontend**: React (Vite, Tailwind CSS, Recharts for analytics, Lucide Icons)
* **Backend**: Go (Clean Architecture, `chi` router for HTTP routing, `pgx/v5` for PostgreSQL connection pooling, `zerolog` for logging)
* **Database**: PostgreSQL (Structured relational model optimized for time-series financial transaction data)
* **Authentication**: JWT (JSON Web Tokens) with Secure HTTP-Only Cookies

---

## 3. High-Level Data Flow
1. **User Authentication**: The user registers or logs in. A JWT token is generated and returned (or stored in a secure cookie).
2. **Tradebook Upload**: The user uploads a Zerodha Kite Tradebook CSV.
3. **Parsing & Ingestion**:
   * The backend validates the CSV structure.
   * Duplicate records are filtered out based on transaction unique signatures.
   * Trades are broken down into BUY/SELL executions.
4. **FIFO P&L Calculation Engine**:
   * The system groups executions by Instrument Symbol.
   * Matches BUY and SELL orders using **FIFO (First In First Out)** matching rules to compute realized P&L.
   * Calculates regulatory and broker charges (STT, Exchange Transaction Charges, GST, Stamp Duty, SEBI turnover fees, and brokerage).
5. **Dashboard Analytics**:
   * The client fetches aggregate metrics (Net P&L, Win Rate, total charges, calendar statistics).
   * Renders interactive charts showing P&L growth, asset allocation, and win/loss ratios.

---

## 4. Logical Components
* **User Manager**: Handles registration, login, session validation, and profiles.
* **Ingestion Manager**: Handles CSV file upload, format detection (Zerodha, Groww, etc.), parsing, and data validation.
* **Portfolio Engine (FIFO)**: Implements FIFO matching algorithm for open/closed positions and realized/unrealized P&L calculations.
* **Tax & Charge Calculator**: Computes exact Zerodha charges (brokerage, STT, GST, Stamp Duty, SEBI charges) based on trade type (Intraday, Delivery, F&O).
* **Analytics & Report Engine**: Aggregates time-series P&L data for calendar views, drawdowns, win-rates, and asset distributions.

---

## 5. Folder Structure (Production Grade)

```
kite-pnl-tracker/
├── docs/
│   ├── HLD.md                   # High-Level Design (This file)
│   └── LLD.md                   # Low-Level Design & Schema Spec
├── backend/
│   ├── cmd/
│   │   └── api/
│   │       └── main.go          # Entrypoint
│   ├── internal/
│   │   ├── auth/                # Authentication logic
│   │   ├── config/              # Environment config loading
│   │   ├── database/            # DB connection pool setup
│   │   ├── models/              # Relational models & structs
│   │   ├── portfolio/           # FIFO matching and analytics calculation
│   │   ├── tradebook/           # CSV Parsing and trade ingestion handlers
│   │   └── utils/               # Shared utilities
│   ├── db/
│   │   ├── migrations/          # SQL migrations
│   │   └── seeds/               # SQL seeding scripts with demo data
│   ├── go.mod
│   └── go.sum
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/          # Reusable UI elements (Charts, Metrics, Modal)
│   │   ├── context/             # React State & Auth Context
│   │   ├── pages/               # Dashboard, Trade Log, Upload page
│   │   ├── services/            # API client service calls
│   │   ├── styles/              # Global CSS & Tailwind config
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── docker-compose.yml           # Runs Go API, PostgreSQL & React frontend
└── README.md                    # Setup and running instructions
```

---

## 6. Security and Compliance
* **Data Isolation**: Multi-tenant model where each user's portfolio data is isolated using a `user_id` partition index.
* **Password Hashing**: Bcrypt with a work factor of 12.
* **API Security**: CORS restricted to valid domains, JWT authentication required for all portfolio routes, input validation and sanitization on all endpoints.
