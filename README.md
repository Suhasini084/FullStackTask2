# GlassMarket: Multi-Client Service Marketplace (Glassmorphism Theme)

A premium, production-ready Multi-Client Service Marketplace platform styled with a sleek **Glassmorphism Theme**. Features rich dark mode aesthetics, backdrop blurs, floating ambient background glows, and interactive hover feedback. 

This platform connects **Customers** who want to browse and purchase services, **Merchants** (service providers) who manage services, pricing, and availability calendars, and **Admins** who approve merchants, resolve disputes, manage categories, and analyze platform performance.

---

## 🌟 Key Features

### 1. Merchant Portal
*   **Registration & Auth**: Professional sign-up flow including business profile creation (business name, category, and bio). New merchant accounts are created in a `Pending` state and must be approved by an Admin.
*   **Service Catalog CRUD**: Create and manage service listings, edit details, set prices, and upload base64 images.
*   **Availability Planner**: Interactive slot scheduler where merchants define available days of the week and daily hours/slots.
*   **Order Management**: View active service orders, accept pending bookings, and mark work as completed to release escrow funds.
*   **Performance Metrics**: Real-time sales volume tracking, average ratings, and reviews counter.

### 2. Customer Portal
*   **Search & Discovery**: Interactive home search bar filtering by keyword and category badges.
*   **Detailed Catalog**: Detailed page views for each service featuring glassmorphic components, availability calendars, slot selection, and customer reviews.
*   **Visual Stripe Checkout**: Premium visual credit card simulation showing sequential gateway status transitions (*"Verifying Credentials"*, *"Securing Escrow"*, *"Reserving Slot"*) prior to finalizing orders.
*   **Order History**: Manage ongoing orders, track order states, submit dispute claims for problematic orders, and rate completed services.

### 3. Admin Portal
*   **Merchant Approval Queue**: Review pending merchant signups, approve their credentials, or suspend active accounts.
*   **Dispute Arbitration**: Intercept disputed orders, review customer claims, and decide whether to release funds to the merchant or refund the customer.
*   **Category Management**: Add, update, or remove service category classification tags.
*   **Platform Analytics**: Premium custom analytics charts showing global sales volume and dispute distribution (built using native CSS grids and Flexbox).

---

## 🛠️ Technology Stack

*   **Frontend**: React (Vite-powered Single Page Application), React Router, Lucide Icons.
*   **Backend**: Node.js & Express API server.
*   **Styling**: Pure **Vanilla CSS** (`src/index.css`) containing full custom properties for glassmorphism blurs, ambient glow bubbles, and animations.
*   **Database**: MongoDB via Mongoose.
*   **Zero-Configuration Fallback**: If a local MongoDB instance is not detected, the backend **automatically falls back to a file-based JSON database** (`backend/db/data/`), allowing the system to run out-of-the-box without manual database configurations.

---

## 🚀 Quick Start Guide

### 📦 1. Pre-requisites
Make sure you have [Node.js](https://nodejs.org/) installed (v16+ recommended).

### ⚙️ 2. Clone and Install Dependencies
If dependencies are not already installed, run:
```bash
# In the root folder of the project
cd backend
npm install

cd ../frontend
npm install
```

### 🖥️ 3. Running the Dev Servers
You can run the backend and frontend servers in separate terminal sessions:

#### Run Backend Server:
```bash
cd backend
npm run dev
```
*The backend API will start on **http://localhost:5000**. If MongoDB is not running locally, it will automatically log that it is using the local JSON-file fallback.*

#### Run Frontend Server:
```bash
cd frontend
npm run dev
```
*The frontend Vite dev server will start (typically on **http://localhost:5173**).*

---

## 🔑 Seeded Accounts (Playground Credentials)
The database auto-seeds on initial boot with default categories and three playground accounts for immediate evaluation:

| Role | Email Address | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@glassmarket.com` | `password123` |
| **Merchant** | `merchant@glassmarket.com` | `password123` |
| **Customer** | `customer@glassmarket.com` | `password123` |

---

## 📂 Project Architecture

```
.
├── backend/
│   ├── db/                 # DB configuration & JSON local fallback engine
│   ├── middleware/         # JWT Auth and Role guarding middleware
│   ├── routes/             # REST Endpoints (Auth, Services, Orders, Reviews, Admin)
│   ├── server.js           # Server entry point
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable UI (Navbar, StarRating)
│   │   ├── context/        # Global Auth State & API endpoints
│   │   ├── pages/          # Home, Login, Register, Dashboards, Service Details, Checkout
│   │   ├── index.css       # Core styling & glassmorphism theme rules
│   │   └── App.jsx         # Client-side router layout
│   └── package.json
├── docs/
│   ├── internship_report.md  # Detailed software design and database specs
│   └── deployment_guide.md   # Deployment checklist for Vercel, Render, and MongoDB Atlas
└── README.md               # Quickstart and project overview
```
