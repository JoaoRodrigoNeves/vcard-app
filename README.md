# VCard — Digital Wallet Platform

## Overview

VCard is a full-stack digital wallet simulation platform developed as part of a Bachelor's degree in Computer Engineering.

The application allows users to manage virtual wallets, perform simulated financial transactions, monitor spending and receive real-time notifications. Administrators can manage users and monitor platform activity.

## Features

- User authentication and authorisation
- Digital wallet management
- Simulated financial transactions
- Money requests and transfers
- Transaction history and filtering
- Financial statistics and dashboards
- Savings management
- Administrative user management
- Real-time notifications using WebSockets
- REST API integration

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | PHP, Laravel 10 |
| Frontend | Vue 3, PrimeVue, Pinia |
| Real-time Communication | Node.js, Socket.IO |
| Authentication | Laravel API Authentication |
| Data Visualisation | Chart.js |
| Build Tools | Composer, npm, Vite |

## Architecture

```mermaid
flowchart TD
    A[Users] --> B[Vue.js Frontend]
    B -->|REST API| C[Laravel Backend]
    B <-->|WebSockets| D[Node.js / Socket.IO]
    C --> E[(Relational Database)]
```

## Repository Structure

- `backend/` — Laravel REST API and business logic
- `frontend/` — Vue.js web application
- `websockets/` — Node.js real-time communication server

## Screenshots

### Login

![Login](login-page.png)

### User Dashboard

![User Dashboard](userDashboard-page.png)

### Financial Statistics

![Financial Statistics](userStats-page.png)

### Administration Dashboard

![Administration Dashboard](admin-dashboard.png)

### User Management

![User Management](admin-userList.png)

### Real-time Transaction Notifications

![Transaction Request](websocketAskTransaction.png)

![Transaction Notification](websocketSentTransaction.png)

## Getting Started

### Prerequisites

- PHP 8.1 or later
- Composer
- Node.js and npm
- Relational database

### Backend

```bash
cd backend
composer install
```

Configure the Laravel environment variables, database connection and API authentication before starting the application.

```bash
php artisan key:generate
php artisan migrate
php artisan serve
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### WebSocket Server

```bash
cd websockets
npm install
node index.js
```

The WebSocket server listens on port 8080.

## Academic Context

This project was developed during the Bachelor's degree in Computer Engineering at the Polytechnic Institute of Leiria.

It focuses on distributed application development, REST API design, database management, real-time communication and full-stack software engineering.

The original academic specification is available [here](2023-24-EI-DAD-project.pdf).

## Disclaimer

This application is an academic simulation and does not process real financial transactions. It is intended for educational and demonstration purposes only and is not suitable for production use.
