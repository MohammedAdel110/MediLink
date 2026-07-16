<div align="center">
  <img src="logo.png" alt="MediLink Logo" width="300"/>

  # 💊 MediLink (formerly Pharma-Bridge)
  
  **Bridging the Gap Between Patients and Pharmacies with Seamless Prescription Deliveries**
  
  [![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20Vite%20%7C%20TypeScript-blue.svg)](#)
  [![Backend](https://img.shields.io/badge/Backend-ASP.NET%20Core%20%7C%20C%23-purple.svg)](#)
  [![Styling](https://img.shields.io/badge/Styling-Tailwind%20CSS-38B2AC.svg)](#)
  [![Real-time](https://img.shields.io/badge/Real--time-SignalR-orange.svg)](#)
</div>

<br />

## 📖 Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Architecture & Tech Stack](#architecture--tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Contributing](#contributing)
- [License](#license)

---

## 🚀 About the Project

**MediLink** is a comprehensive full-stack healthcare platform designed to seamlessly connect patients with local pharmacies. Patients can easily submit prescription requests from the comfort of their homes, while registered pharmacies can view these requests, place competitive bids, and fulfill orders efficiently. 

With integrated real-time notifications, location-based services, and an intuitive dashboard, MediLink ensures that getting medications is as fast, secure, and transparent as possible.

---

## ✨ Key Features

### 🧑‍⚕️ For Patients
- **Prescription Uploads:** Securely upload images or details of your prescriptions.
- **Request Tracking:** Track the status of your medication requests in real-time.
- **Location Services:** Use the integrated map picker to set accurate delivery locations.
- **Order Management:** View order history and manage your healthcare profile.

### 🏥 For Pharmacies
- **Live Bidding System:** View nearby patient requests and submit bids to fulfill them.
- **Pharmacy Dashboard:** Manage orders, track active bids, and monitor performance.
- **Real-Time Notifications:** Get instant alerts for new local requests via SignalR.
- **Profile Management:** Update pharmacy details, operating hours, and delivery zones.

---

## 🛠 Architecture & Tech Stack

The project is structured as a **Monorepo** containing both the Frontend and the Backend applications.

### 💻 Frontend
- **Framework:** React 18 with Vite
- **Language:** TypeScript
- **Styling:** Tailwind CSS & Shadcn UI components
- **State Management:** React Query (TanStack Query) & Zustand
- **Routing:** React Router v6
- **Real-time:** SignalR Client

### ⚙️ Backend
- **Framework:** ASP.NET Core Web API (.NET 8)
- **Language:** C#
- **Database:** Entity Framework Core (SQL Server / PostgreSQL)
- **Architecture:** Clean Architecture / CQRS
- **Real-time:** ASP.NET Core SignalR
- **Authentication:** JWT (JSON Web Tokens)

---

## 📂 Repository Structure

```text
MediLink/
├── backend/                  # ASP.NET Core API
│   ├── Core/                 # Domain Entities & Interfaces
│   ├── Infrastructure/       # Database Context & Repositories
│   ├── PharmaBridge.Shared/  # Shared DTOs and Utilities
│   └── PharmaBridge.Web/     # Controllers & API Entry Point
│
├── frontend/                 # React Vite Application
│   ├── src/
│   │   ├── features/         # Feature-based module grouping (orders, patient, pharmacy...)
│   │   ├── shared/           # Shared UI components and hooks
│   │   ├── lib/              # Library configurations (Axios, React Query)
│   │   └── ...
│   └── package.json
│
└── README.md                 # Project Documentation
```

---

## 🚦 Getting Started

Follow these instructions to get a local copy of the project up and running.

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server or any configured database provider

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Restore NuGet packages:
   ```bash
   dotnet restore
   ```
3. Apply database migrations:
   ```bash
   dotnet ef database update --project Infrastructure --startup-project PharmaBridge.Web
   ```
4. Run the API:
   ```bash
   dotnet run --project PharmaBridge.Web
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install NPM packages:
   ```bash
   npm install
   ```
3. Set up your environment variables by creating a `.env` file based on `.env.example`.
4. Start the development server:
   ```bash
   npm run dev
   ```

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

<br />

<div align="center">
  <i>Built with ❤️ for a healthier world.</i>
</div>
