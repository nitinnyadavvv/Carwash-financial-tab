

# 🚗 Car Wash Dashboard – Financial Module

A centralized financial management module for a car wash management system, designed to track revenue, expenses, chemical usage costs, profit margins, and operational efficiency across services and vehicles.

---

## Overview / Description

The **Car Wash Dashboard – Financial Module** provides real-time visibility into the financial health of car wash operations. It enables admins and managers to monitor daily revenue, service-wise income, chemical consumption costs per car, operational expenses, and overall profitability through a clean, analytics-driven dashboard.

This module integrates seamlessly with service bookings, inventory, and operations to deliver accurate financial insights and decision-making support.

---

## Table of Contents

* [Features](#features)
* [Screenshots](#screenshots)
* [Tech Stack](#tech-stack)
* [Getting Started](#getting-started)
* [Usage](#usage)
* [Configuration](#configuration)
* [Contributing](#contributing)
* [License](#license)

---

## Features

### Financial Overview

* 📊 Daily, weekly, and monthly revenue tracking
* 💰 Total income by service type and vehicle category
* 📈 Profit & loss summary
* 🧮 Net margin calculations

### Chemical Cost Management

* 🧴 Chemical-wise cost configuration
* 🚘 Cost per car calculation based on service type
* 📉 Chemical usage vs revenue comparison
* 📦 Inventory consumption impact on finances

### Expense Tracking

* 🧾 Fixed and variable expense logging
* ⚡ Utilities, labor, maintenance cost tracking
* 📊 Expense categorization and summaries

### Analytics & Reports

* 📈 Interactive charts and trend analysis
* 📤 Financial report export (CSV/Excel)
* 🕒 Date-range based financial filtering
* 🔍 Service-wise profitability insights

### Admin Controls

* 🔐 Role-based financial data access
* ✏️ Edit and update pricing and cost parameters
* 📋 Audit-friendly financial records


---

## Tech Stack

* **Frontend:** React.js, Chart.js / Recharts, Tailwind CSS
* **Backend:** Node.js, Express.js (REST APIs)
* **Database:** MongoDB
* **Authentication:** JWT-based authentication
* **State Management:** Redux / Context API
* **Reporting:** CSV & Excel export utilities

---

## Getting Started

### Prerequisites

* Node.js 18+
* MongoDB
* Environment variable support (.env)

### Backend Setup

```bash
git clone https://github.com/your-org/carwash-dashboard.git
cd backend
npm install
cp .env.example .env
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Configuration

Create a `.env` file in the backend root directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/carwash_dashboard
JWT_SECRET=your_jwt_secret

DEFAULT_CURRENCY=INR
TAX_PERCENTAGE=18
```

---

## Usage

Once the application is running:

* Dashboard Access:
  `http://localhost:3000/dashboard/financials`

### Typical Flow

1. Services are completed and recorded
2. Chemical usage is calculated per service
3. Revenue and expenses are logged automatically
4. Financial metrics are updated in real time
5. Admin reviews profitability and performance

---

## Contributing

Contributions are welcome for performance improvements, analytics enhancements, and reporting features.

1. Fork the repository
2. Create a feature branch
3. Commit changes with descriptive messages
4. Open a Pull Request

Ensure all financial calculations are tested before submission.

---

## License

This project is proprietary software developed for **Car Wash Operations Dashboard**.
Unauthorized distribution, modification, or reuse is not permitted without written approval.

---

## Contact / Credits

**Client:** Cameron
**Development Partner:** Relu Consultancy




