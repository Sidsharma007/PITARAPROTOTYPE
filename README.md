🛒 Pitara Prototype

Pitara is a local commerce app to empower Kirana stores and compete with quick commerce players.
This repo contains the Customer App, Store App (POS + Inventory), Delivery Partner App, Admin Panel, and Firebase Backend.

📂 Project Structure
pitara-prototype/
│── customer-app/     # Customer-facing app (React Native Expo)
│── store-app/        # Store-owner app with POS + inventory
│── delivery-app/     # Delivery partner app
│── admin-panel/      # Web admin dashboard (Next.js + Tailwind)
│── backend/          # Firebase Cloud Functions + Firestore schema
│── shared/           # Shared components, utils, constants
│── docs/             # Architecture, DB schema, roadmap

🚀 Tech Stack
Frontend

React Native (Expo) → Customer, Store, Delivery apps

Next.js + Tailwind → Admin Panel

NativeWind + Shadcn → UI consistency

React Navigation → App navigation

Zustand → Lightweight state management

Backend

Firebase (Firestore, Auth, Functions)

Firebase Cloud Messaging → Notifications

Google Maps API → Store discovery & live delivery tracking

Razorpay/UPI → Payments (MVP: UPI intent-based)

🔑 Core Features (Prototype)
Customer App

OTP login (phone)

Nearby store discovery

Product search + categories

Cart + checkout (UPI, COD)

Order tracking + push notifications

Rewards (₹1 = 1 point, referral bonuses)

Store App

Easy onboarding (KYC optional)

Inventory management (manual + barcode scan)

POS system with billing (text/voice command: “Bill for Suha, Brownie ₹60”)

Order management (accept/reject)

Sales dashboard + settlements

Delivery App

Rider login & verification

Order pickup/drop with live navigation

Earnings wallet + payout

Admin Panel

Manage merchants, customers, delivery partners

Commission & settlement settings

Analytics dashboard (orders, revenue, churn)
