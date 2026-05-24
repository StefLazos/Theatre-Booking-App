# Theatre Booking Mobile App

A full-stack mobile application developed for **CN6035 – Mobile & Distributed Systems**.
The system allows users to browse theatres and performances, view available showtimes, select seats, and create online reservations through a modern React Native interface.

## Project Overview

This project was designed as a distributed system with three main parts:

- **Mobile client** built with **React Native (Expo)**
- **REST API backend** built with **Node.js + Express**
- **Relational database** built with **MySQL / MariaDB**

The application demonstrates:

- user registration and login
- JWT-based authentication
- theatre and show browsing
- showtime retrieval
- seat availability handling
- reservation creation, update, and cancellation
- reservation history in the user profile

## Main Features

### User Features
- Register a new account
- Log in with email and password
- Browse available theatres
- View shows for a selected theatre
- Open show details and available showtimes
- Select seats from the seat grid
- Create a reservation
- View reservation history in the profile
- Cancel an existing reservation

### Backend Features
- REST API with modular routes and controllers
- JWT authentication for protected endpoints
- Validation for reservation requests
- Transaction-based reservation logic
- Seat locking using database transactions to avoid double booking

## Technology Stack

### Mobile
- React Native
- Expo
- React Navigation
- Axios
- Expo Secure Store
- Expo Linear Gradient

### Backend
- Node.js
- Express.js
- mysql2
- dotenv
- jsonwebtoken
- morgan
- cors

### Database
- MySQL / MariaDB
- SQL schema + seed data

## Project Structure

```text
/theatre-booking-app
  /backend
    /src
      /config
      /controllers
      /middleware
      /routes
      /utils
    /sql
    package.json
    .env.example
  /mobile
    /src
      /api
      /components
      /context
      /navigation
      /screens
      /theme
      /utils
    App.js
    package.json
  README.md
```

## Database Summary

The database contains the following main tables:

- `users`
- `theatres`
- `shows`
- `showtimes`
- `seat_layout`
- `showtime_seats`
- `reservations`
- `reservation_seats`

### Seed Data Included
- **6 theatres**
- **12 shows**
- **36 showtimes**
- **48 seats per showtime**
- demo users
- sample reservations

## Installation Guide

## 1. Prerequisites

Install the following tools first:

- **Node.js** (recommended v18 or v20)
- **npm**
- **MySQL** or **MariaDB**
- **Expo Go** on your phone or an Android emulator

## 2. Clone / Extract the Project

```bash
cd theatre-booking-app
```

## 3. Backend Setup

```bash
cd backend
npm install
```

Create the environment file:

### Windows PowerShell
```powershell
Copy-Item .env.example .env
```

### macOS / Linux / Git Bash
```bash
cp .env.example .env
```

Edit `.env` and configure the database credentials:

```env
PORT=5000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=theatre_booking
JWT_SECRET=my_super_secret_key_123456
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:8081
```

## 4. Database Setup

Run the schema and seed files.

### Windows PowerShell
```powershell
Get-Content -Raw -Encoding UTF8 ".\\sql\\schema.sql" | mysql --default-character-set=utf8mb4 -u root -p
Get-Content -Raw -Encoding UTF8 ".\\sql\\seed.sql" | mysql --default-character-set=utf8mb4 -u root -p
```

### Standard terminal / CMD
```bash
mysql -u root -p < sql/schema.sql
mysql -u root -p < sql/seed.sql
```

> If `mysql` is not recognized in Windows, use the full path to `mysql.exe`.

## 5. Start the Backend Server

```bash
npm run dev
```

The API runs at:

```text
http://localhost:5000/api
```

You can test it quickly in a browser or Postman:

```text
http://localhost:5000/api/theatres
```

## 6. Mobile App Setup

Open a second terminal:

```bash
cd mobile
npm install
npm start
```

## API Base URL Configuration

Open:

```text
mobile/src/api/client.js
```

Default value:

```js
export const API_BASE_URL = 'http://10.0.2.2:5000/api';
```

Use the correct base URL depending on your environment:

- **Android Emulator:** `http://10.0.2.2:5000/api`
- **iOS Simulator:** `http://localhost:5000/api`
- **Real device on same Wi-Fi:** `http://YOUR_LOCAL_IP:5000/api`

Example:

```js
export const API_BASE_URL = 'http://192.168.1.15:5000/api';
```

## Running with Expo Go

1. Start the backend with `npm run dev`
2. Start the mobile app with `npm start`
3. Scan the QR code with **Expo Go**
4. Make sure the phone and computer are on the same Wi-Fi network
5. If using a real device, update `API_BASE_URL` with your local IP address

## Demo Accounts

### Customer Account
- **Email:** `demo@theaterapp.com`
- **Password:** `Password123!`

### Admin Account
- **Email:** `admin@theaterapp.com`
- **Password:** `Ticket456!`

## Main API Endpoints

### Authentication
- `POST /api/auth/register`
- `POST /api/auth/login`

### Theatre and Show Data
- `GET /api/theatres`
- `GET /api/shows`
- `GET /api/shows/:id`
- `GET /api/showtimes?showId=1`
- `GET /api/seats/:showtimeId`

### Reservations
- `GET /api/reservations/my`
- `POST /api/reservations`
- `PUT /api/reservations/:id`
- `DELETE /api/reservations/:id`

## Reservation Logic

The reservation process is transaction-based:

1. the client selects a showtime and seat IDs
2. the backend checks availability
3. rows are locked with SQL transaction logic
4. reservation data is inserted
5. seat status changes from `available` to `reserved`

This helps prevent multiple users from booking the same seat at the same time.

## UI / Design Notes

The mobile app uses a modern dark theme with:

- rounded cards
- high contrast typography
- gradient action buttons
- clean seat map layout
- simple navigation flow


## Troubleshooting

### Backend cannot connect to database
- verify `DB_USER` and `DB_PASSWORD` in `.env`
- make sure MySQL/MariaDB is running
- confirm the database import completed successfully

### Mobile app cannot reach backend
- check `API_BASE_URL`
- use your local IP if testing on a real device
- confirm backend is running on port `5000`

### Expo issues
```bash
npm start -- --clear
```

## Possible Future Improvements

- admin dashboard
- search filters by genre, date, and theatre
- push notifications
- payment integration
- seat category analytics
- better role-based access control

## Author Notes

This project was built as a course assignment prototype focusing on architecture, API design, database structure, and mobile usability rather than production deployment.
