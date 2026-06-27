# 💰 GirviBook Pro — Multi-Tenant Pawn Shop Management System

> A full-stack web application built for **jewellery pawn shop owners** to digitally manage pledged items, calculate interest, track transactions, and generate reports — all isolated per-user with a multi-tenant MongoDB architecture.

![Dashboard](docs/screenshots/dashboard.png)

---

## 🚀 Live Features

| Feature | Description |
|---|---|
| 🔐 **Multi-Tenant Auth** | Each owner gets their own isolated MongoDB database on signup |
| 💎 **Lend Management** | Record pledged gold/silver items with weight, tanch (purity), and amount |
| 📈 **Smart Interest Calculator** | Calculates pro-rated monthly interest across multiple top-up amounts |
| 💳 **Credit Risk Checker** | Compares current gold/silver market rates vs outstanding loans + interest and generates WhatsApp alerts |
| 📋 **Archived Logs** | Searchable history of all settled transactions with month/year filters |
| 📊 **CA / ITR Reports** | Separate report module for accountant submissions |
| 📥 **Export to Excel & PDF** | Export active transactions, logs, and CA reports to `.xlsx` or `.pdf` |
| 🔑 **Forgot Password** | Identity-verified password reset flow |

---

## 🖼️ Screenshots

<table>
  <tr>
    <td><img src="docs/screenshots/login.png" alt="Login" width="250"/><br/><p align="center">Login</p></td>
    <td><img src="docs/screenshots/dashboard.png" alt="Dashboard" width="250"/><br/><p align="center">Dashboard</p></td>
    <td><img src="docs/screenshots/lend_form.png" alt="Lend Form" width="250"/><br/><p align="center">Lend Form</p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/interest_calculator.png" alt="Interest Calculator" width="250"/><br/><p align="center">Interest Calculator</p></td>
    <td><img src="docs/screenshots/credit_check_form.png" alt="Credit Check" width="250"/><br/><p align="center">Credit Risk Check</p></td>
    <td><img src="docs/screenshots/active_transactions.png" alt="Active Transactions" width="250"/><br/><p align="center">Active Transactions</p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/logs.png" alt="Logs" width="250"/><br/><p align="center">Archived Logs</p></td>
    <td><img src="docs/screenshots/ca_reports.png" alt="CA Reports" width="250"/><br/><p align="center">CA / ITR Reports</p></td>
    <td><img src="docs/screenshots/signup.png" alt="Signup" width="250"/><br/><p align="center">Signup</p></td>
  </tr>
</table>

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Express.js Server                  │
│                                                       │
│  ┌──────────┐   ┌────────────────┐   ┌───────────┐  │
│  │  Auth     │   │  Transaction   │   │  Reports  │  │
│  │  Routes   │   │  Routes        │   │  Routes   │  │
│  └──────────┘   └────────────────┘   └───────────┘  │
│                          │                            │
│              ┌───────────▼──────────┐                │
│              │  Tenant Middleware    │                │
│              │  (resolves per-user   │                │
│              │   MongoDB connection) │                │
│              └───────────┬──────────┘                │
└──────────────────────────┼──────────────────────────-┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
    ┌──────▼──────┐ ┌──────▼──────┐ ┌─────▼──────┐
    │  bank_<num> │ │  bank_<num> │ │ bank_<num> │
    │  (Owner A)  │ │  (Owner B)  │ │ (Owner C)  │
    └─────────────┘ └─────────────┘ └────────────┘
           MongoDB — one database per owner (tenant)
```

### Key Design Decisions

- **Multi-Tenancy via Dynamic MongoDB Connections** — On login, the tenant middleware resolves the owner's dedicated database and attaches `req.Transaction`, `req.Log`, and `req.calog` models scoped to that DB. Zero data leakage between owners.
- **Session-based Auth with MongoStore** — Sessions are persisted in MongoDB so the server can restart without logging users out.
- **Interest Calculation Engine** — Supports an initial principal + up to 3 sequential top-up amounts, each with their own start date, so interest accrues correctly on each tranche.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Node.js, Express.js 5 |
| **Database** | MongoDB, Mongoose |
| **Templating** | EJS |
| **Auth** | bcryptjs, express-session, connect-mongo |
| **Exports** | ExcelJS (`.xlsx`), PDFKit (`.pdf`) |
| **Dev Tools** | nodemon, dotenv |

---

## ⚙️ Getting Started

### Prerequisites
- Node.js v18+
- MongoDB running locally on port `27017`

### Installation

```bash
# Clone the repository
git clone https://github.com/aaditya-loops/GirviBook-Pro.git
cd GirviBook-Pro

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your MongoDB URI

# Run in development mode
npm run dev

# Or production
npm start
```

The server starts at **http://localhost:3000**

### Environment Variables

```env
MONGO_URI=mongodb://127.0.0.1:27017/bankApp
```

---

## 📁 Project Structure

```
├── app.js                   # Entry point — Express setup, MongoDB connect, session
├── config/
│   ├── db.js                # Main DB connection
│   └── tDb.js               # Tenant DB connection factory
├── controllers/
│   ├── authController.js    # Signup, login, logout, password reset
│   └── transactionController.js  # Lend, interest calc, delete, export, logs
├── middlewares/
│   └── tenantMiddleware.js  # Resolves per-user DB and injects models into req
├── models/
│   ├── Owner.js             # Owner schema (main DB)
│   ├── Transaction.js       # Active transaction schema (tenant DB)
│   ├── logs.js              # Archived transaction schema (tenant DB)
│   └── calog.js             # CA/ITR report schema (tenant DB)
├── routes/
│   ├── authRoutes.js        # Auth routes
│   └── transactionRoutes.js # All business logic routes
├── views/                   # EJS templates
├── public/                  # Static assets (CSS)
└── docs/screenshots/        # App screenshots
```

---

## 🔒 Security Notes

- Passwords are hashed with **bcryptjs** (salt rounds: 10)
- `.env` is excluded from version control via `.gitignore`
- Sessions are stored server-side in MongoDB — not exposed to the client
- Each tenant's data lives in an isolated database — cross-tenant access is architecturally prevented

---

## 📄 License

[MIT](LICENSE) — © 2025 Aaditya Vijay

---

## 👤 Author

**Aaditya Vijay**  
B.Tech Student @ IIIT Kota  
GitHub: [@aaditya-loops](https://github.com/aaditya-loops)

Built to solve a real-world problem for small jewellery pawn shop businesses in India — replacing paper ledgers with a secure, digital multi-tenant system.
