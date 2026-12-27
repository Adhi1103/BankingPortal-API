
💻 BankingPortal-UI (Frontend)

A modern, responsive frontend for the Banking Portal web application built with Angular, TypeScript, and Tailwind CSS. It connects to the BankingPortal-API Spring Boot backend to provide user authentication, account management, fund transfers, deposits, withdrawals, OTP verification, and transaction analytics.

✨ Features

Authentication: User registration, login, OTP verification, and password reset.

JWT Integration: Automatic Bearer token attachment via Angular HTTP Interceptor (auth.interceptor.ts) and protected routes using auth.guard.ts.

Dashboard & Analytics: Account details card, user profile card, daily/monthly transaction bar, line, and pie charts.

Banking Operations: Deposit money, withdraw money, transfer funds between accounts, and create/update account PIN.

Transaction History: View and download past transactions.

Responsive UI: Styled with Tailwind CSS for desktop and mobile screens.

🛠️ Tech Stack

Framework: Angular

Language: TypeScript

Styling: Tailwind CSS, CSS3, HTML5

HTTP & Routing: Angular HttpClient, Angular Router, Route Guards & Interceptors

Backend API: BankingPortal-API (Spring Boot + MySQL)

📂 Project Structure

src/
├── app/
│   ├── components/     # Dashboard, Login, Register, OTP, Deposit, Withdraw, Transfer, Charts, etc.
│   ├── guards/         # auth.guard.ts (protects authenticated routes)
│   ├── services/       # api.service.ts, auth.service.ts, loader/country-code services
│   ├── util/           # Form utilities
│   ├── app-routing.module.ts
│   ├── app.module.ts
│   └── auth.interceptor.ts
├── assets/             # Logos and images
└── environment/        # environment.ts (local API URL) & environment.prod.ts


🚀 Getting Started (Local Setup)

Prerequisites

Node.js (LTS version) and npm

Running instance of BankingPortal-API on http://localhost:8080

VS Code (recommended)

1. Clone the Repository

git clone https://github.com/YOUR-USERNAME/BankingPortal-UI.git
cd BankingPortal-UI


2. Configure the Backend API URL

Open src/environment/environment.ts and confirm apiUrl points to your running Spring Boot backend:

export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api',
  tokenName: 'authToken',
  origin: 'http://localhost:4200'
};


3. Install Dependencies

npm install


(If you see peer dependency warnings, run npm install --legacy-peer-deps.)

4. Run the Application

npm start


Open your browser and go to http://localhost:4200.

🤝 Credits & License

This project is adapted for learning and portfolio demonstration from the original open-source BankingPortal-UI project.
