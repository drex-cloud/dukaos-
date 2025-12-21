# 🛒 DukaOS - Premium Retail Management System

**DukaOS** is a high-performance, full-stack shop operating system designed for luxury retail boutiques and high-end electronics stores. It streamlines complex business operations, from real-time inventory management to multi-role point-of-sale transactions.



---

## 🚀 Live Demo
**Frontend:** [https://duka-os.vercel.app](https://operatingsystem-lemon.vercel.app/)  
**Backend API:** [https://dukaos-backend.onrender.com/api](https://dukaos-backend.onrender.com/api)  
*(Note: Backend may take ~60 seconds to spin up on initial load due to Render's free tier sleep cycle.)*

---

## ✨ Key Features

- **Multi-Role Security:** Custom middleware for Admin, Manager, and Cashier roles.
- **Dynamic Dashboard:** Real-time financial analytics including Net Profit, Revenue, and Expense tracking.
- **Smart Inventory:** Automated stock level monitoring with "Low Stock" visual alerts.
- **Modern POS:** Fast, mobile-responsive Point of Sale interface with automated receipt calculation.
- **Expense Management:** Detailed tracking of business overheads (Rent, Marketing, Logistics).

---

## 🛠️ Technical Stack

### **Frontend** (React + Vite)
- **Framework:** React 18 with Functional Components & Hooks.
- **Routing:** React Router DOM (v6) with Protected Middleware.
- **Styling:** Tailwind CSS for a professional, "Luxury Boutique" aesthetic.
- **Icons:** Lucide React for consistent UI iconography.
- **Auth:** JWT (JSON Web Token) decoding for session management.

### **Backend** (Django + Neon)
- **API:** Django REST Framework (DRF).
- **Database:** PostgreSQL (Hosted on Neon DB).
- **Authentication:** SimpleJWT with customized Token Serializers.
- **CORS:** Configured for secure communication between Vercel and Render.

---

## 📂 Repository Structure

```text
DukaOS/
├── frontend/        # React + Tailwind + Vite (Deployed on Vercel)
├── backend/         # Django REST Framework (Deployed on Render)
└── README.md        # Project Documentation
