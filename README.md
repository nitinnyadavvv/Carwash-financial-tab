
# 🚗 Car Wash Dashboard – Financial Module

A centralized, analytics-driven **financial intelligence module** for car wash operations. This module tracks revenue, expenses, chemical usage costs, profit margins, and operational efficiency across services, vehicles, and time periods—enabling data-backed financial decision-making.

---

## 1. Overview

The **Car Wash Dashboard – Financial Module** is a core component of the Car Wash Management System, built to provide **real-time visibility into the financial health** of one or multiple car wash locations.

It consolidates operational data (services, vehicles, chemical usage, inventory, labor, and expenses) into a **single financial layer**, delivering:

* Accurate revenue reporting
* Cost attribution per service and per vehicle
* Profitability analysis
* Expense control
* Actionable financial insights for admins and managers

The module integrates seamlessly with:

* Service booking systems
* Inventory & chemical tracking
* Operational workflows
* Admin & audit systems

---

## 2. Key Objectives

* Provide **transparent financial reporting**
* Enable **cost-to-revenue mapping** at service level
* Track **chemical consumption impact on profitability**
* Monitor **fixed and variable expenses**
* Improve **operational and pricing decisions**
* Support **audits and financial reviews**

---

## 3. Core Features

### 3.1 Financial Overview

A high-level snapshot of business performance.

**Capabilities:**

* 📊 Daily, weekly, monthly revenue tracking
* 💰 Total income segmented by:

  * Service type (basic wash, premium wash, detailing, etc.)
  * Vehicle category (car, SUV, truck, etc.)
* 📈 Profit & loss summary
* 🧮 Net margin & gross margin calculations
* 📆 Historical comparisons and trends

---

### 3.2 Chemical Cost Management

Tracks how chemical consumption affects profitability.

**Capabilities:**

* 🧴 Chemical-wise cost configuration (per unit)
* 🚘 Cost per car calculation based on:

  * Service type
  * Vehicle category
  * Chemical consumption rules
* 📉 Chemical cost vs revenue analysis
* 📦 Inventory usage impact on financials
* ⚠️ Cost leakage detection due to over-usage

**Example Insight:**

> “Premium wash margin dropped by 4% due to increased shampoo consumption.”

---

### 3.3 Expense Tracking

Tracks both **fixed** and **variable** expenses to provide accurate net profitability.

**Supported Expenses:**

* 🧾 Fixed expenses:

  * Rent
  * Salaries
  * Insurance
* ⚡ Variable expenses:

  * Utilities (water, electricity)
  * Maintenance
  * Consumables
  * Labor overtime
* 🧑‍🔧 Labor cost attribution
* 📊 Expense categorization & summaries
* 📉 Expense-to-revenue ratios

---

### 3.4 Analytics & Reporting

Turns raw financial data into actionable insights.

**Capabilities:**

* 📈 Interactive charts and trend analysis
* 🕒 Date-range based financial filtering
* 🔍 Service-wise and vehicle-wise profitability analysis
* 📤 Export financial reports:

  * CSV
  * Excel
* 📊 Revenue vs cost vs profit visualization

---

### 3.5 Admin Controls & Governance

Ensures data integrity and access control.

**Capabilities:**

* 🔐 Role-based access control:

  * Admin
  * Manager
  * Finance/Audit
* ✏️ Update pricing, tax, chemical cost parameters
* 📋 Audit-friendly financial logs
* 🕵️ Change tracking for financial configurations
* 🧾 Read-only views for auditors

---

## 4. System Architecture (High Level)

```text
Service Booking / Operations
        ↓
Chemical Usage & Inventory
        ↓
Revenue + Cost Calculation Engine
        ↓
Financial Database
        ↓
Analytics & Reporting APIs
        ↓
Financial Dashboard (UI)
```

---

## 5. Tech Stack

### Frontend

* **React.js**
* **Chart.js / Recharts** (data visualization)
* **Tailwind CSS** (UI styling)

### Backend

* **Node.js**
* **Express.js** (REST APIs)

### Database

* **MongoDB**

  * Financial records
  * Expense logs
  * Configuration data

### Authentication & Security

* **JWT-based authentication**
* Role-based authorization

### State Management

* Redux / Context API

### Reporting & Export

* CSV & Excel export utilities

---

## 6. Getting Started

### 6.1 Prerequisites

* Node.js **v18+**
* MongoDB (local or hosted)
* Environment variable support (`.env`)

---

### 6.2 Backend Setup

```bash
git clone https://github.com/your-org/carwash-dashboard.git
cd backend
npm install
cp .env.example .env
npm run dev
```

---

### 6.3 Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## 7. Configuration

Create a `.env` file in the backend root:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/carwash_dashboard
JWT_SECRET=your_jwt_secret

DEFAULT_CURRENCY=INR
TAX_PERCENTAGE=18
```

**Configurable Parameters:**

* Currency
* Tax percentage
* Pricing rules
* Chemical cost rates
* Expense categories

---

## 8. Usage

### Dashboard Access

```
http://localhost:3000/dashboard/financials
```

---

### Typical Financial Data Flow

1. A service is completed
2. Vehicle type and service type are recorded
3. Chemical usage is calculated automatically
4. Revenue and costs are logged
5. Expenses are applied
6. Profitability metrics are recalculated
7. Dashboard updates in real time

---

## 9. Use Cases

* 📊 Daily revenue review by managers
* 🧮 Profit margin analysis per service
* 🧴 Chemical cost optimization
* 📉 Expense control & budgeting
* 📈 Growth and trend analysis
* 🧾 Audit & compliance reporting

---

## 10. Contributing

We welcome contributions that improve:

* Performance
* Financial accuracy
* Analytics depth
* Reporting features
* Code quality & documentation

### Contribution Steps

1. Fork the repository
2. Create a feature branch
3. Commit changes with clear messages
4. Open a Pull Request

⚠️ **All financial logic must include test coverage.**

---

## 11. License

This project is **proprietary software** developed for the **Car Wash Operations Dashboard**.

* Unauthorized redistribution is prohibited
* Modification requires written approval
* Commercial reuse without permission is not allowed

---

## 12. Contact / Credits

**Client:** Cameron
**Development Partner:** Relu Consultancy

