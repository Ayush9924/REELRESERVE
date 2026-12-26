# 🎬 REEL RESERVE
### Premium Cinema Ticket Booking & Management System

REEL RESERVE is a full-stack cinema ticket booking and management platform built using the MERN stack (MongoDB, Express.js, React.js, and Node.js).

The application provides customers with an interactive cinema booking experience where they can explore movies, view showtimes, select seats, book tickets, and manage reservations. It also provides an administrative dashboard for managing movies, cinemas, screens, showtimes, customers, and bookings.

The project demonstrates practical full-stack development concepts, including REST API development, database integration, authentication, role-based access control, booking workflows, and responsive user interface design.

---

## 🌐 Live Application

| Resource | Link |
|---|---|
| Live Demo | [REEL RESERVE](https://reelreserve.vercel.app) |
| GitHub Repository | [REELRESERVE](https://github.com/Ayush9924/REELRESERVE) |

---

## ✨ Key Features

### Customer Module

- Browse available movies and view detailed movie information.
- Search and filter movies.
- Explore cinemas and available showtimes.
- Interactive cinema seat selection.
- Multiple seating categories: Premium Lounge, Gold, and Regular.
- Temporary seat reservation and hold functionality.
- Simulated payment options, including UPI, Card, and Net Banking.
- QR-code-based digital booking confirmation.
- Customer dashboard and booking history.
- Reservation cancellation functionality.

### Admin Module

- Secure administrator authentication.
- Role-based access control.
- Dashboard with booking statistics and analytics.
- Movie management with CRUD operations.
- Cinema and screen management.
- Showtime scheduling and management.
- Booking and customer management.
- Offer management.
- Data visualization using Recharts.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js 18, Vite |
| Styling | Tailwind CSS |
| UI Components | Lucide React |
| Animations | Framer Motion |
| Routing | React Router |
| API Communication | Axios |
| Data Visualization | Recharts |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Security | Express Rate Limit, CORS |
| QR Generation | QRCode |
| Deployment | Vercel, Render/Railway |

---

## 🏗️ Application Architecture

REEL RESERVE follows a client-server architecture that separates the frontend, backend, and database responsibilities.

```text
                 CUSTOMER / ADMIN
                        |
                        v
               REACT FRONTEND
                  (VITE)
                        |
                        v
                AXIOS HTTP CLIENT
                        |
                        v
                EXPRESS SERVER
                        |
              MIDDLEWARE LAYER
             /        |        \
       Authentication Validation Authorization
                        |
                        v
                 API ROUTES
                        |
                        v
                  CONTROLLERS
                        |
                        v
                   MONGOOSE
                        |
                        v
                    MONGODB
```

### Architecture Overview

**Frontend:** React handles the user interface, navigation, movie browsing, seat selection, booking workflows, and administrative dashboards.

**Backend:** Node.js and Express.js provide REST APIs, handle business logic, validate requests, and manage authentication and authorization.

**Database:** MongoDB stores application information, including users, movies, cinemas, screens, showtimes, bookings, and related records.

**Authentication:** JWT-based authentication is used to protect authorized routes and manage user access.

---

## 📁 Project Structure

```text
REELRESERVE/
│
├── client/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── seed/
│   ├── tests/
│   ├── utils/
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── README.md
└── .gitignore
```

The project is organized into separate frontend and backend applications to maintain modularity and make development and maintenance easier.

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the project:

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Ayush9924/REELRESERVE.git

cd REELRESERVE
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory.

Configure the following environment variables:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_random_secret
NODE_ENV=development
```

Replace the placeholder values with your actual local configuration.

Start the backend development server:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd client
npm install
```

Create a `.env` file inside the `client` directory:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed in your terminal, normally:

```text
http://localhost:5173
```

---

## 🔌 API Modules

The backend provides REST API functionality across the following modules:

| Module | Functionality |
|---|---|
| Authentication | Registration, login, current user |
| Movies | Movie listing, details, creation, updating, deletion |
| Cinemas | Cinema listing, details, creation, deletion |
| Showtimes | Showtime listing, scheduling, deletion |
| Bookings | Seat holds, offers, confirmation, history, cancellation |
| Administration | Dashboard statistics, bookings, customers, offers |

Protected API routes require the appropriate authentication and authorization.

---

## 🧪 Testing and Quality Assurance

Testing is an important part of the development process.

The main application workflows considered for verification include:

- User registration and login.
- Authentication and protected routes.
- Movie browsing and searching.
- Cinema and showtime retrieval.
- Seat selection and reservation.
- Booking confirmation.
- Booking cancellation.
- Admin dashboard and management operations.
- API input validation and error handling.
- MongoDB data operations.
- Frontend production build.

The application should be tested using a combination of API testing, database verification, and manual user workflow testing.

---

## 🤖 AI-Assisted Development – Code0

Code0 was included in the development workflow as an AI-assisted development tool.

It supports the development process by helping analyze existing code, understand application architecture, identify potential issues, suggest implementation improvements, and assist with debugging and testing.

The use of AI assistance is intended to improve development efficiency while maintaining independent understanding and responsibility for the final implementation.

### Code0 Development Activities

The following areas represent the development activities used to structure Code0-assisted work:

**1. Project Architecture and Code Understanding**
- Reviewing the MERN project structure.
- Understanding frontend-backend communication.
- Examining API routes, controllers, and database models.

**2. Booking and Seat Reservation Logic**
- Reviewing the seat reservation workflow.
- Identifying possible booking conflicts.
- Examining reservation consistency and concurrency handling.

**3. Authentication and Authorization**
- Reviewing JWT authentication.
- Examining protected API routes.
- Checking role-based access restrictions.

**4. API Validation and Error Handling**
- Reviewing backend request validation.
- Examining error responses.
- Improving consistency in API handling.

**5. Testing and Debugging**
- Reviewing important application workflows.
- Identifying potential edge cases.
- Examining test coverage and possible improvements.

### Independent Verification

AI-generated suggestions must be reviewed before being incorporated into the application.

Independent verification includes:

- Inspecting modified source code.
- Understanding the purpose of implementation changes.
- Testing API requests and responses.
- Checking database records and operations.
- Verifying authentication and authorization behavior.
- Testing customer and administrator workflows.
- Reviewing test and production build results.

**Developer Responsibility:** Code0 serves as a development assistant. The developer remains responsible for understanding, reviewing, validating, and maintaining the final implementation.

---

## 🔐 Security Considerations

The application uses security-related mechanisms such as:

- JWT-based authentication.
- Password hashing with bcryptjs.
- Role-based access control.
- Express rate limiting.
- CORS configuration.
- Backend input validation.
- Protected administrative routes.
- Environment-based configuration.

Sensitive information such as database credentials, JWT secrets, and API keys should be maintained in environment variables and excluded from version control.

---

## 🚀 Deployment

The application uses separate deployment configurations for the frontend and backend.

### Frontend Deployment

The frontend is deployed using Vercel.

- Framework: React with Vite.
- Root directory: `client`.
- Production API URL: Configured using `VITE_API_URL`.

Live URL: https://reelreserve.vercel.app

### Backend Deployment

The backend is designed for deployment on platforms such as Render or Railway.

- Root directory: `server`.
- Build/install command: `npm install`.
- Start command: `npm start`.
- Required configuration: MongoDB connection string and JWT secret.

The deployed backend must allow requests from the frontend origin through its CORS configuration.

---

## ⚠️ Known Limitations

- Payment processing is simulated; a live payment gateway is not integrated.
- Production reliability depends on proper backend configuration, database availability, and verified booking concurrency controls.
- Deployment and environment configuration may require adjustment for different hosting environments.

---

## 👨‍💻 Developer

**Kumar Ayush**

B.Tech – Computer Science and Engineering  
Lovely Professional University

GitHub: [Ayush9924](https://github.com/Ayush9924)

---

## 📌 Project Information

**Project:** REEL RESERVE  
**Category:** Full-Stack Web Application  
**Architecture:** MERN Stack  
**Purpose:** Cinema Ticket Booking and Management  
**Assessment:** Software Developer Intern – Frigga Cloud Labs

---

⭐ Thank you for exploring REEL RESERVE!

If you find this project interesting, feel free to explore the repository and share your feedback.
