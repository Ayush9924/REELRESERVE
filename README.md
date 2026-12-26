# 🎬 REEL RESERVE
### Premium Cinema Hall Ticket Booking & Management System

**Your next movie night, perfectly booked.**

A full-stack MERN application for cinema discovery, movie ticket reservations, interactive seat selection and cinema management.

[![React](https://img.shields.io/badge/React-18-blue?logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-green?logo=node.js)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-API-black?logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb)](https://www.mongodb.com/)
[![Vite](https://img.shields.io/badge/Vite-Frontend-purple?logo=vite)](https://vite.dev/)

**Live Application:** https://reelreserve.vercel.app

**GitHub Repository:** https://github.com/Ayush9924/REELRESERVE

**Assessment:** Software Developer Intern – Technical Assessment

**Organization:** Frigga Cloud Labs

**Developer:** Kumar Ayush

---

# 1. Project Overview

REEL RESERVE is a full-stack cinema discovery and ticket booking platform designed to simplify the movie booking experience.

The application allows customers to discover movies, explore cinemas, select showtimes, choose auditorium seats and complete ticket reservations through a simulated payment process.

It also provides an administrative dashboard for managing movies, cinemas, screens, showtimes, customers and reservations.

One of the key engineering features is its server-side temporary seat reservation mechanism, designed to prevent conflicting bookings and reduce double-booking scenarios.

The application follows a modular client-server architecture using MongoDB, Express.js, React.js and Node.js.

## Problem Statement

Traditional cinema booking workflows can involve several challenges:

- Difficulty discovering movies and available showtimes.
- Unclear seat availability during booking.
- Multiple customers attempting to reserve the same seat.
- Manual management of cinema schedules and reservations.
- Limited visibility into booking and revenue information.

REEL RESERVE addresses these problems through a centralized cinema booking and management application.

## Project Objectives

- Develop a functional full-stack MERN application.
- Provide a simple and responsive movie booking experience.
- Implement secure authentication and authorization.
- Manage cinema data using MongoDB.
- Develop reusable frontend components and REST APIs.
- Handle seat reservations and booking workflows.
- Maintain readable, modular and maintainable code.

---

# 2. Features and Functionality

## Customer Module

### Movie Discovery
- Cinematic homepage with featured movies.
- Now Showing and Upcoming Premieres sections.
- Movie search by title, actor and synopsis.
- Filtering by genre, language and release status.
- Movie information and synopsis.

### Cinema and Showtime Selection
- Cinema discovery and selection.
- Available auditorium and screen information.
- Date-based showtime filtering.
- Showtime and seat availability information.

### Interactive Seat Selection
- Interactive cinema auditorium layout.
- Multiple seating categories:
  - Premium Lounge
  - Gold
  - Regular
- Live ticket price calculation.
- Temporary seat reservation.
- Server-side protection against conflicting bookings.
- Automatic expiry of temporary seat holds.

### Booking and Payment
- Simulated payment checkout.
- UPI payment simulation.
- Credit/debit card simulation.
- Net banking simulation.
- Payment success and failure handling.
- Booking confirmation.

### Digital Tickets
- QR-code-based digital cinema passes.
- Booking reference information.
- Printable ticket layout.
- Personal reservation history.
- Booking cancellation.

## Admin Module

### Dashboard and Analytics
- Total bookings.
- Gross revenue statistics.
- Active customer information.
- Movie catalogue statistics.
- Revenue trends using Recharts.

### Movie Management
- Add movies.
- View movie information.
- Update movie details.
- Delete movies.
- Manage posters, backdrops, cast and genres.

### Cinema and Screen Management
- Add cinema venues.
- Configure screens and auditorium formats.
- Manage cinema facilities.
- Maintain cinema information.

### Showtime Management
- Schedule movie screenings.
- Assign movies to screens.
- Configure screening dates and times.
- Set seat category pricing.
- Validate scheduling conflicts.

### Reservation and Customer Management
- View customer reservations.
- Monitor booking information.
- Manage customer accounts.
- Handle reservation and cancellation operations.

---

# 3. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js 18, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| Password Security | bcryptjs |
| API Communication | Axios, REST APIs |
| Routing | React Router DOM |
| Charts | Recharts |
| Animations | Framer Motion |
| Icons | Lucide React |
| Notifications | React Hot Toast |
| QR Generation | QRCode |
| Rate Limiting | express-rate-limit |
| Deployment | Vercel and backend hosting provider |

---

# 4. Application Architecture

REEL RESERVE follows a three-layer client-server-database architecture.

### Architecture Overview

```text
                  REEL RESERVE APPLICATION
                            |
              +-------------+-------------+
              |                           |
        FRONTEND CLIENT               BACKEND SERVER
              |                           |
        React.js + Vite               Node.js + Express
              |                           |
        React Components              REST API Routes
              |                           |
        React Router                  Controllers
              |                           |
        Axios API Services            Middleware
              |                           |
              +------------+--------------+
                           |
                     HTTP / JSON
                      JWT Auth
                           |
                           v
                     MONGODB DATABASE
                           |
                 +---------+---------+
                 |         |         |
               Users    Movies    Cinemas
                 |         |         |
              Bookings  Screens  Showtimes
```

### Frontend Architecture

The React frontend is responsible for:

- Rendering the user interface.
- Handling customer interactions.
- Managing application navigation.
- Communicating with backend APIs.
- Displaying movie, cinema and booking information.
- Managing the customer and administrator experiences.

### Backend Architecture

The Express.js backend is responsible for:

- Processing HTTP requests.
- Authentication and authorization.
- Validating incoming data.
- Executing application business logic.
- Managing booking operations.
- Interacting with MongoDB.
- Handling errors and returning API responses.

### Database Architecture

MongoDB stores the application's persistent information through Mongoose models.

The database includes collections for:

- Users
- Movies
- Cinemas
- Screens
- Showtimes
- Bookings

---

# 5. Project Structure

```text
REELRESERVE/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   ├── hooks/
│   │   └── assets/
│   │
│   ├── .env.example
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
│   │
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
├── docs/
│   ├── screenshots/
│   └── code0-evidence/
│
├── .gitignore
├── package.json
└── README.md
```

*Note: The documentation and evidence directories are intended to contain the assessment materials added during final preparation.*

---

# 6. Important Application Workflows

## User Authentication Workflow

1. User opens the application.
2. User registers or logs in.
3. Backend validates the submitted information.
4. Passwords are handled using bcryptjs.
5. JWT authentication is used to authorize protected requests.
6. Role-based middleware controls customer and administrator access.

## Movie Booking Workflow

1. Customer explores available movies.
2. Customer selects a movie.
3. Customer chooses a cinema.
4. Customer selects an available showtime.
5. Customer selects seats from the interactive auditorium layout.
6. Backend processes the temporary seat reservation.
7. Customer proceeds to checkout.
8. Payment simulation returns success or failure.
9. Successful payment leads to booking confirmation.
10. A digital ticket with a QR code is generated.

## Seat Reservation Workflow

The application implements a server-side temporary seat hold mechanism.

The intended workflow is:

1. Customer selects available seats.
2. The backend checks their availability.
3. A temporary reservation is created.
4. The seat hold remains valid for the configured period.
5. The customer completes the simulated payment process.
6. Successful payment confirms the reservation.
7. Expired holds can be released for future bookings.

This mechanism is designed to reduce conflicting seat reservations.

---

# 7. REST API Documentation

The application exposes REST APIs through Express.js.

## Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a customer |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Retrieve authenticated user |

## Movie APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/movies` | Retrieve movies |
| GET | `/api/movies/:id` | Retrieve movie details |
| POST | `/api/movies` | Add a movie |
| PUT | `/api/movies/:id` | Update a movie |
| DELETE | `/api/movies/:id` | Delete a movie |

## Cinema APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/cinemas` | Retrieve cinemas |
| GET | `/api/cinemas/:id` | Retrieve cinema details |
| POST | `/api/cinemas` | Add a cinema |
| DELETE | `/api/cinemas/:id` | Delete a cinema |

## Showtime APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/showtimes` | Retrieve showtimes |
| GET | `/api/showtimes/:id` | Retrieve showtime and seat information |
| POST | `/api/showtimes` | Create a showtime |
| DELETE | `/api/showtimes/:id` | Delete a showtime |

## Booking APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/bookings/hold` | Temporarily reserve seats |
| POST | `/api/bookings/:id/apply-offer` | Apply an offer |
| POST | `/api/bookings/confirm` | Confirm a booking |
| GET | `/api/bookings/my-bookings` | Retrieve personal bookings |
| GET | `/api/bookings/:id` | Retrieve booking details |
| POST | `/api/bookings/:id/cancel` | Cancel a booking |

## Admin APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/admin/dashboard` | Retrieve dashboard statistics |
| GET | `/api/admin/bookings` | Retrieve reservations |
| GET | `/api/admin/customers` | Retrieve customers |
| GET | `/api/admin/offers` | Retrieve promotional offers |

**Note:** Protected endpoints require appropriate authentication and authorization. Request and response formats should be verified against the current implementation.

---

# 8. Installation and Setup Instructions

## Prerequisites

Install the following:

- Node.js v18 or above.
- npm v10 or above.
- MongoDB local installation or MongoDB Atlas account.
- Git.
- Visual Studio Code (recommended).

## Step 1: Clone the Repository

```bash
git clone https://github.com/Ayush9924/REELRESERVE.git
```

Navigate to the project:

```bash
cd REELRESERVE
```

## Step 2: Install Backend Dependencies

```bash
cd server
npm install
```

## Step 3: Configure Backend Environment Variables

Create a `.env` file inside the `server` directory.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_random_secret
JWT_EXPIRE=7d
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Replace the MongoDB connection string and JWT secret with your own values.

Never commit real environment credentials to GitHub.

## Step 4: Install Frontend Dependencies

Open another terminal:

```bash
cd REELRESERVE/client
npm install
```

Create a `.env` file inside the `client` directory.

```env
VITE_API_URL=http://localhost:5000/api
```

Use the backend URL configured for your environment.

## Step 5: Populate Demo Data

From the server directory:

```bash
npm run seed
```

This runs the existing database seeding script.

## Step 6: Start the Backend

Inside the server directory:

```bash
npm start
```

The backend is configured to run on:

```text
http://localhost:5000
```

## Step 7: Start the Frontend

Inside the client directory:

```bash
npm run dev
```

The Vite development server is configured to run on:

```text
http://localhost:5173
```

Open the frontend URL in your browser.

---

# 9. Application Screenshots and Demonstration

Screenshots should demonstrate the actual working application.

### Homepage and Movie Discovery

![Homepage](docs/screenshots/homepage.png)

### Movie Details and Showtime Selection

![Movie Details](docs/screenshots/movie-details.png)

### Interactive Seat Selection

![Seat Selection](docs/screenshots/seat-selection.png)

### Booking Confirmation and Digital Ticket

![Booking Confirmation](docs/screenshots/booking-confirmation.png)

### Admin Dashboard

![Admin Dashboard](docs/screenshots/admin-dashboard.png)

### Live Application

https://reelreserve.vercel.app

### Video Demonstration

[Add your public demonstration video link here.]

*Replace the screenshot paths with actual images committed to the repository.*

---

# 10. Testing and Debugging

Testing is important to ensure the application works correctly across its major workflows.

The following scenarios are included in the verification plan.

| Test Scenario | Expected Behaviour |
|---|---|
| User Registration | Valid customer account creation |
| User Login | Successful authentication |
| Invalid Login | Appropriate error response |
| Protected Routes | Unauthorized requests rejected |
| Movie Search | Correct search results |
| Cinema Selection | Correct cinema information |
| Showtime Selection | Relevant showtimes displayed |
| Seat Reservation | Temporary seat hold created |
| Duplicate Reservation | Conflicting booking prevented |
| Seat Hold Expiry | Expired seats become available |
| Payment Success | Booking confirmed |
| Payment Failure | Booking not incorrectly confirmed |
| Ticket Generation | Digital ticket and QR code generated |
| Booking Cancellation | Correct cancellation handling |
| Admin Authorization | Only authorized users access admin operations |

### Testing Approach

The verification process includes:

- Frontend workflow testing.
- Backend API testing.
- MongoDB operation verification.
- Authentication and authorization testing.
- Booking and seat reservation testing.
- Error handling and debugging.
- Production build verification.

### Testing Results

Actual test outcomes, screenshots and any discovered limitations should be documented before final submission.

---

# 11. Code Quality and Development Practices

The project follows maintainable software development practices.

### Modular Architecture

Frontend components and backend responsibilities are separated into appropriate directories.

### REST API Design

The application uses HTTP methods and structured API routes for application operations.

### Authentication and Authorization

JWT-based authentication and role-based authorization are implemented for protected functionality.

### Password Security

bcryptjs is used for password hashing.

### Environment Configuration

Sensitive configuration values are maintained through environment variables.

### Error Handling

Backend middleware and validation are used to handle application errors.

### Database Integration

MongoDB and Mongoose are used for persistent data storage and model management.

### Version Control

Git and GitHub are used to manage the source code and development history.

---

# 12. AI Development Experience – Code0

**AI Development Tool:** Code0 VS Code Extension

**Provider:** Frigga Cloud Labs

**Marketplace:** https://marketplace.visualstudio.com/items?itemName=frigga.code0

Code0 was used as an AI-assisted development tool during the technical assessment.

The objective was to use AI assistance to improve development efficiency, understand the existing codebase, review implementation approaches, identify issues and support testing.

AI-generated suggestions were reviewed and independently verified before being incorporated into the application.

The developer remains responsible for understanding, validating and maintaining the final implementation.

## 12.1 Code0 Development Activities

The following activities document the use of Code0 during development.

### Activity 1: Codebase Understanding and Architecture Analysis

**Objective:** Understand the existing project structure and application workflow.

**Tasks:**
- Analyze the React frontend architecture.
- Understand Express backend organization.
- Identify MongoDB models and relationships.
- Trace API routes and controllers.
- Understand the authentication workflow.

**Code0 Assistance:** [Add the actual prompt and summary of Code0's response.]

**Independent Verification:** [Mention the files and functions you inspected.]

**Final Outcome:** [Document the actual result.]

### Activity 2: REST API Development and Review

**Objective:** Review and improve backend API implementation.

**Tasks:**
- Analyze API route organization.
- Review controller responsibilities.
- Check request validation.
- Review response handling.
- Identify potential API errors.

**Code0 Assistance:** [Add actual prompt and response summary.]

**Independent Verification:** [Document API requests tested and their results.]

**Final Outcome:** [Document actual changes.]

### Activity 3: MongoDB Integration and Schema Review

**Objective:** Review database integration and data management.

**Tasks:**
- Analyze Mongoose schemas.
- Review model relationships.
- Examine database operations.
- Review validation and data consistency.
- Identify potential database issues.

**Code0 Assistance:** [Add actual prompt and response summary.]

**Independent Verification:** [Document database operations verified.]

**Final Outcome:** [Document actual result.]

### Activity 4: Debugging and Error Handling

**Objective:** Identify and resolve an actual application issue.

**Tasks:**
- Analyze an identified bug.
- Understand its root cause.
- Review possible solutions.
- Improve error handling where necessary.
- Retest the affected workflow.

**Code0 Assistance:** [Document the actual debugging prompt.]

**Independent Verification:** [Explain how the issue was reproduced and retested.]

**Final Outcome:** [Describe the verified fix.]

### Activity 5: Testing and Code Refactoring

**Objective:** Improve application reliability and maintainability.

**Tasks:**
- Review important application workflows.
- Identify missing test scenarios.
- Examine code duplication.
- Review component and controller structure.
- Validate relevant changes.

**Code0 Assistance:** [Document the actual prompt and suggestions.]

**Independent Verification:** [Add actual test results and code review findings.]

**Final Outcome:** [Describe the verified improvements.]

### Code0 Evidence

Screenshots of actual Code0 interactions and development activities will be maintained in:

```text
docs/
└── code0-evidence/
    ├── activity-1-architecture.png
    ├── activity-2-api-review.png
    ├── activity-3-mongodb-review.png
    ├── activity-4-debugging.png
    └── activity-5-testing.png
```

---

# 13. Known Limitations

- The payment system uses a simulated checkout rather than a live payment gateway.
- Additional limitations will be documented based on testing.
- The application depends on the configured MongoDB connection and backend availability.
- Production deployment configuration may differ from local development settings.

---

# 14. Deployment

The frontend is deployed using Vercel.

**Frontend:** https://reelreserve.vercel.app

The backend is configured for deployment using a Node.js-compatible hosting provider such as Render or Railway.

### Frontend Deployment

1. Import the GitHub repository into Vercel.
2. Set the root directory to `client`.
3. Select Vite as the framework.
4. Configure the build command:

```bash
npm run build
```

5. Set the output directory to `dist`.
6. Configure `VITE_API_URL` with the deployed backend API URL.

### Backend Deployment

1. Connect the GitHub repository to your backend hosting provider.
2. Set the root directory to `server`.
3. Configure the build command:

```bash
npm install
```

4. Configure the start command:

```bash
npm start
```

5. Add the required environment variables.
6. Configure MongoDB Atlas connectivity.
7. Set the frontend URL in `CLIENT_URL`.

---

# 15. Project Information

| Field | Details |
|---|---|
| Project | REEL RESERVE |
| Project Type | Full-Stack Web Application |
| Technology | MERN Stack |
| Developer | Kumar Ayush |
| Assessment Organization | Frigga Cloud Labs |
| Position | Software Developer Intern |
| AI Development Tool | Code0 |
| Repository | https://github.com/Ayush9924/REELRESERVE |
| Live Application | https://reelreserve.vercel.app |

---

# 16. Acknowledgement

REEL RESERVE demonstrates practical full-stack development through a cinema ticket booking and management application.

The project covers frontend development, backend API design, database integration, authentication, application workflows, debugging and testing.

The development process also incorporates AI-assisted development through Code0, with emphasis on independent verification and understanding of the implementation.

**Developed by Kumar Ayush**

[GitHub](https://github.com/Ayush9924) | [REEL RESERVE Repository](https://github.com/Ayush9924/REELRESERVE)
