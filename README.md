# MERN Expense Tracker

A full-stack expense management application built using the MERN (MongoDB, Express.js, React, Node.js) stack.  
It allows users to track income and expenses, categorize transactions, and visualize spending patterns.

## 🚀 Features
- User authentication (login & register)
- Add, edit, and delete transactions
- Categorize expenses (food, bills, shopping, etc.)
- Real-time transaction updates
- Monthly expense summary
- Responsive UI for mobile & desktop

## 🛠 Tech Stack
**Frontend:** React.js, CSS, Bootstrap  
**Backend:** Node.js, Express.js  
**Database:** MongoDB, Mongoose  
**Authentication:** JWT (JSON Web Tokens), bcrypt.js  
**Others:** Axios, dotenv

## 📂 Project Structure
- **frontend/** – React app for the user interface
- **backend/** – REST API using Express.js & MongoDB
- **config/** – Database configuration
- **routes/** – API endpoints for transactions and users
- **models/** – MongoDB schemas

## ⚙️ Installation & Setup
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/mern-expense-tracker.git

# Backend setup
cd backend
npm install
npm start

# Frontend setup
cd ../frontend
npm install
npm start
