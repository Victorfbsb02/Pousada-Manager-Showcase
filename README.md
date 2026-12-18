# 🏨 Pousada Manager

### Hospitality Management System | Python · Django · SQLite

A web-based hospitality management system designed around the real operational challenges of a family-owned guesthouse in Brazil.

[🚀 Live Demo](https://pousada-manager-villa-demo.onrender.com/pousadas/1/) | [📊 Financial Dashboard](https://pousada-manager-villa-demo.onrender.com/pousadas/1/financeiro/visao/) | [📅 Booking Calendar](https://pousada-manager-villa-demo.onrender.com/pousadas/1/hospedagens/calendario/)

![Pousada Manager dashboard with monthly financial results and operational indicators](assets/screenshots/dashboard.png)

> The demonstration is publicly accessible, uses fictional data, and provides read-only access. The interface is currently available in Portuguese.

## Product Screenshots

The following screenshots show real screens from the public read-only demonstration. All displayed records are fictional.

### Financial Dashboard

![Financial dashboard with revenue, expenses, cash flow, margins, and period comparisons](assets/screenshots/financial-dashboard.png)

Tracks revenue and expenses alongside cash flow and management indicators, helping operators review financial performance for a selected period.

### Booking Calendar

![Booking calendar filtered to room 04, showing its monthly availability](assets/screenshots/booking-calendar.png)

Presents room availability by day and lets staff review the monthly schedule and filter by room.

### Monthly Rentals

![Monthly rental summary showing units, payment status, and expected receipts, with resident names outside the captured area](assets/screenshots/monthly-rentals.png)

Summarizes rental units, expected and received payments, pending balances, and overdue amounts.

### Occupancy Report

![Occupancy report listing daily room inventory and occupied room counts](assets/screenshots/financial-reports.png)

Provides a daily view of room inventory and occupancy to support operational planning and performance review.

---

## 📖 About the Project

Pousada Manager originated from my experience supporting the operations of my family's hospitality business.

Managing reservations, accommodation availability, financial records, and monthly rentals across separate tools created an opportunity to develop a centralized management system.

This project combines software development, business analysis, financial management, and practical problem-solving.

It was developed as a personal initiative and university extension project supported by AI-assisted development workflows.

---

## 🎯 Business Challenges

The system was designed to address several operational challenges:

- Fragmented reservation and financial records
- Limited visibility into business performance
- Risk of overlapping accommodation bookings
- Manual management of recurring rental payments
- Difficulty tracking outstanding balances
- Maintaining historical financial accuracy

---

## ⚙️ Core Features

### 🛏️ Accommodation Management

- Reservation management
- Interactive booking calendar
- Guest registration
- Check-in and check-out workflows
- Room availability monitoring
- Cleaning and maintenance workflows

### 📊 Financial Management

- Revenue and expense tracking
- Cash flow monitoring
- Accounts payable and receivable
- Financial dashboards
- Historical financial reports
- Financial period closing
- Partial payments and payment reversals

### 🏠 Monthly Rental Management

- Rental unit registration
- Tenant management
- Recurring monthly charges
- Rent adjustments
- Rental history
- Outstanding balance tracking
- Prevention of overlapping rental agreements

### 📈 Business Intelligence

- Occupancy rates
- Average Daily Rate (ADR)
- Revenue per Available Room (RevPAR)
- Revenue and expense comparisons
- Business performance indicators
- Historical trend analysis

### 🔐 Access Control & Data Integrity

- Role-based access control
- Restricted administrative features
- Business rule validation
- Historical financial record preservation
- Database migrations

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | Python |
| Web Framework | Django |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Demo Hosting | Render |
| Development | AI-assisted workflows |
| Quality Assurance | Automated testing and manual validation |

---

## 🧠 Technical Challenges

### Preventing Overlapping Rentals

The application implements business rules to prevent conflicting rental agreements for the same unit.

### Preserving Financial History

Rent adjustments apply according to their effective dates while preserving previously issued charges and historical financial records.

### Preventing Duplicate Records

During validation in an isolated demonstration database, a migration process linked 51 existing charges.

A second execution linked zero additional charges, demonstrating repeatable behavior without duplicating those records.

---

## 🧪 Testing & Validation

Results from the latest reported development validation:

| Validation | Result |
|---|---|
| Automated tests passed | 124 |
| Failed automated tests | 0 |
| Interface combinations reviewed | 48 |
| Database migration checks | Passed |
| Django system checks | Passed |

Testing activities included financial integrity, business rules, duplicate prevention, interface behavior, and concurrent charge generation.

Further production-readiness testing is planned.

---

## 👨‍💻 My Contribution

My involvement in this project includes:

- Identifying real business requirements
- Translating operational needs into software features
- Defining business rules
- AI-assisted software development
- Reviewing application behavior
- Functional testing and validation
- Planning future improvements

I use AI development tools to support implementation while remaining involved in requirements, decision-making, testing, and product direction.

---

## 🗺️ Development Roadmap

- [x] Reservation management
- [x] Financial management
- [x] Monthly rental management
- [x] Operational dashboards
- [x] Automated testing
- [x] Public demonstration deployment
- [ ] English language support
- [ ] PostgreSQL validation
- [ ] Enhanced accessibility
- [ ] Production security review
- [ ] Backup and recovery validation
- [ ] Real-world pilot deployment

---

## 📌 Project Status

**Functional prototype — Active development**

The application is currently undergoing development and validation.

This repository serves as a public portfolio and technical case study. The application source code remains private.

The public demonstration contains fictional data exclusively.

---

## 👤 Author

**Victor Fernandes Costa**

Data Science Student | Python & Django | IT Infrastructure

📍 Brasília, Brazil

- [LinkedIn](https://www.linkedin.com/in/victorfernandescosta/)
- [GitHub](https://github.com/Victorfbsb02)
- [Live Demonstration](https://pousada-manager-villa-demo.onrender.com/pousadas/1/)

🌎 Open to international remote opportunities.
