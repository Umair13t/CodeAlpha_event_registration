# Event Registration System — Backend API

A production-style backend for an **Event Registration System**, built with **Express.js**, **MongoDB (Mongoose)**, and **JWT authentication**. Built for an internship project but structured the way a real company-level service would be.

## Features

- **Auth**: register/login with hashed passwords (bcrypt), JWT-based sessions, role-based access control (`user`, `organizer`, `admin`)
- **Events**: full CRUD, public listing with search/filter/pagination, event details with live seat availability
- **Registrations**: users register/cancel for events, organizers/admins view attendee lists
- **Safety**: atomic seat-capacity checks (no overbooking under concurrent requests), duplicate-registration prevention, ownership checks on every write
- **Production middleware**: centralized error handling, input validation, rate limiting, Helmet, CORS, request logging

## Tech Stack

| Layer          | Choice                          |
|----------------|----------------------------------|
| Server         | Node.js + Express.js             |
| Database       | MongoDB + Mongoose ODM           |
| Auth           | JWT + bcrypt                     |
| Validation     | express-validator                |

## Project Structure

```
event-registration-backend/
├── config/
│   └── db.js                  # MongoDB connection
├── controllers/
│   ├── authController.js
│   ├── eventController.js
│   └── registrationController.js
├── middleware/
│   ├── auth.js                # protect + role authorize
│   ├── errorHandler.js
│   └── validate.js
├── models/
│   ├── User.js
│   ├── Event.js
│   └── Registration.js
├── routes/
│   ├── authRoutes.js
│   ├── eventRoutes.js
│   └── registrationRoutes.js
├── utils/
│   ├── generateToken.js
│   └── seed.js                # sample data seeder
├── .env.example
├── package.json
└── server.js
```

## Data Models

**User**: `name, email (unique), password (hashed), role [user|organizer|admin], phone`

**Event**: `title, description, category, location, startDate, endDate, capacity, seatsBooked, price, bannerImage, organizer (ref User), status [upcoming|ongoing|completed|cancelled], isActive`
- Virtual `seatsAvailable = capacity - seatsBooked`

**Registration**: `user (ref User), event (ref Event), numberOfSeats, status [confirmed|cancelled|waitlisted], notes, cancelledAt`
- Unique partial index on `(user, event)` while `status = confirmed` — prevents duplicate active registrations, but allows re-registering after cancelling.

## Setup

### 1. Prerequisites
- Node.js 18+
- A MongoDB instance (local install or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)

### 2. Install & configure
```bash
cd event-registration-backend
npm install
cp .env.example .env
# then edit .env: set MONGO_URI and a strong JWT_SECRET
```

### 3. (Optional) Seed sample data
```bash
npm run seed
```
This creates:
- `admin@example.com` / `admin123` (admin)
- `organizer@example.com` / `organizer123` (organizer)
- `user@example.com` / `user1234` (regular user)
- 2 sample events

### 4. Run
```bash
npm run dev     # with nodemon, auto-restarts
# or
npm start
```
Server starts on `http://localhost:5000` (or your `PORT`). Check `GET /api/health`.

## API Reference

All request/response bodies are JSON. Protected routes require:
```
Authorization: Bearer <token>
```

### Auth
| Method | Endpoint             | Access  | Description                  |
|--------|-----------------------|---------|-------------------------------|
| POST   | `/api/auth/register`  | Public  | Register (`role` optional: `user` or `organizer`) |
| POST   | `/api/auth/login`     | Public  | Login, returns JWT           |
| GET    | `/api/auth/profile`   | Private | Get own profile              |
| PUT    | `/api/auth/profile`   | Private | Update name/phone/password   |

### Events
| Method | Endpoint                          | Access              | Description |
|--------|-------------------------------------|----------------------|-------------|
| GET    | `/api/events`                       | Public               | List events. Query: `page, limit, search, category, status, upcoming=true` |
| GET    | `/api/events/:id`                   | Public               | Event details |
| POST   | `/api/events`                       | organizer/admin      | Create event |
| PUT    | `/api/events/:id`                   | owner organizer/admin| Update event |
| DELETE | `/api/events/:id`                   | owner organizer/admin| Delete event (+ its registrations) |
| POST   | `/api/events/:id/register`          | Private (any role)   | Register for event. Body: `{ numberOfSeats?, notes? }` |
| GET    | `/api/events/:id/registrations`     | owner organizer/admin| List attendees for an event |

### Registrations
| Method | Endpoint                    | Access             | Description |
|--------|-------------------------------|---------------------|-------------|
| GET    | `/api/registrations/my`       | Private             | My registrations (query: `status`) |
| GET    | `/api/registrations/:id`      | owner/admin         | Single registration details |
| DELETE | `/api/registrations/:id`      | owner/admin         | Cancel a registration (frees the seat) |

### Example: Register & book a seat
```bash
# 1. Register a user
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ali","email":"ali@example.com","password":"pass1234"}'

# 2. Login (grab token from response)
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ali@example.com","password":"pass1234"}'

# 3. Register for an event
curl -X POST http://localhost:5000/api/events/<EVENT_ID>/register \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"numberOfSeats":2}'

# 4. View my registrations
curl http://localhost:5000/api/registrations/my \
  -H "Authorization: Bearer <TOKEN>"

# 5. Cancel a registration
curl -X DELETE http://localhost:5000/api/registrations/<REGISTRATION_ID> \
  -H "Authorization: Bearer <TOKEN>"
```

## Notable Design Decisions

- **No overbooking**: seat reservation uses an atomic `findOneAndUpdate` with a Mongo `$expr` guard, so two simultaneous requests can't both succeed past capacity.
- **Role-based access**: `user` can browse/register/cancel; `organizer` can additionally create/manage their own events and view their attendees; `admin` can manage everything.
- **Consistent error shape**: every error response is `{ success: false, message, errors? }`, handled centrally in `middleware/errorHandler.js`.
- **Extending to PostgreSQL/Django**: the same route/controller/model separation maps directly onto Django (models.py, serializers.py, views.py) or Express+Sequelize/Prisma if the assignment later requires a relational DB — swap out `models/` and the Mongoose calls in `controllers/`.

## Suggested Next Steps (for full "company-level" polish)
- Add automated tests (Jest + Supertest)
- Add refresh tokens / token blacklist on logout
- Add email confirmation on registration (nodemailer)
- Add Swagger/OpenAPI docs at `/api/docs`
- Add Dockerfile + docker-compose for Mongo + API
- Deploy: Render/Railway/EC2 for API, Atlas for MongoDB
