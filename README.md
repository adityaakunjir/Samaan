# Samaan — Multi‑Role Grocery Delivery Platform

A full‑stack grocery delivery platform with **Customer** and **Merchant** web apps powered by a **.NET 8 (ASP.NET Core Web API)** backend. Built with secure authentication, role‑based access, relational data modeling, and deployed on Azure.

## Live Demo
- **Customer App:** https://ashy-rock-061d16910.2.azurestaticapps.net
- **Merchant App:** https://lemon-moss-0d0bd3010.6.azurestaticapps.net
- **Backend Swagger:** https://samaan-api.azurewebsites.net/swagger

## Repositories
- **Backend API (.NET 8):** https://github.com/adityaakunjir/samaan-api
- **Customer App (Next.js):** https://github.com/adityaakunjir/samaan-customer
- **Merchant App (Next.js):** https://github.com/adityaakunjir/samaan-merchant

## Key Features
- **Authentication & Authorization**
  - JWT Bearer authentication
  - Role-based authorization (Customer / Merchant)
  - Google login (server-side token verification)
- **Customer Flow**
  - Browse products, add to cart, checkout
  - View order history and track order status
  - Notifications based on the logged-in user’s order status updates
- **Merchant Flow**
  - Manage products and inventory
  - View orders and update order status
- **Backend & Database**
  - RESTful APIs using ASP.NET Core Controllers
  - EF Core + LINQ for data access and relational modeling
  - SQL Server / Azure SQL (Users, Merchants, Products, Orders, OrderItems)
- **Documentation**
  - Swagger / OpenAPI for API documentation and testing
- **Deployment**
  - Azure App Service (API)
  - Azure Static Web Apps (Customer + Merchant)
  - Azure SQL (Database)

## Architecture
```mermaid
flowchart LR
  C[Customer App\nNext.js] -->|HTTPS| API[ASP.NET Core Web API\n.NET 8]
  M[Merchant App\nNext.js] -->|HTTPS| API
  API --> DB[(Azure SQL Database)]
```

## Tech Stack
- **Backend:** C#, .NET 8, ASP.NET Core Web API, JWT, Role-based Authorization
- **Database:** SQL Server / Azure SQL, Entity Framework Core, LINQ
- **Frontend:** Next.js (React), TypeScript, HTML, CSS
- **Tools/Cloud:** Azure App Service, Azure Static Web Apps, Swagger/OpenAPI, Git/GitHub

## Demo Walkthrough (Suggested)
- Customer: Login → Browse → Cart → Checkout → My Orders → Order Details
- Merchant: Login → Products → Orders → Update Status

## License
MIT (recommended)
