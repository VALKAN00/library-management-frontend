<div align="center">

# 📚 Library Management System — Frontend

**A React dashboard for running a library: books, members, borrowing, reservations, fines and reports.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)

Backend: [library-management-backend](https://github.com/VALKAN00/library-management-backend)

</div>

---

## ✨ Features

### 👤 Members
- Sign up / log in
- Browse books and view book details
- Borrow and reserve books
- Track **my borrowings**, **my reservations** and borrowing **history**
- View and pay **fines**
- Personal dashboard

### 🛠️ Admins
- Admin dashboard with library statistics
- Manage books (add, edit, remove)
- Manage members and users
- Approve and track borrowings and reservations
- Reports

## 🏗️ Tech stack

React · Vite · React Router · MUI & MUI X Data Grid · Axios · Lucide icons

## 🚀 Getting started

```bash
git clone https://github.com/VALKAN00/library-management-frontend.git
cd library-management-frontend
npm install
npm run dev
```

Run the [backend](https://github.com/VALKAN00/library-management-backend) first so the API is available.

## 📂 Structure

```
src
├── api/          # One API module per feature (books, borrowings, fines, ...)
├── components/   # Layout, navbar, book components
├── context/      # Auth state
└── pages/        # Member and admin screens
```
