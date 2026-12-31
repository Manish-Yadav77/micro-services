# Ride-Hailing Microservices Backend

A learning project exploring microservices architecture by building a ride-hailing backend (similar to Uber/Ola) using Node.js, Express, MongoDB, and RabbitMQ.

## Architecture Overview

The project is split into four independent Node.js services communicating through an API Gateway and RabbitMQ message broker:

```
uber-microservice-backend-project/
├── gateway/          # API Gateway (port 3000) - Single entry point, routes requests
├── user/             # User Service (port 3001) - Registration, login, JWT auth, profile
├── captain/          # Captain/Driver Service (port 3002) - Driver accounts, availability, ride acceptance
└── ride/             # Ride Service (port 3003) - Ride creation, status management
```

Each service has its own `package.json`, database connection, and business logic — fully decoupled.

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Runtime** | Node.js, Express |
| **Database** | MongoDB (Mongoose ODM) — separate DB per service |
| **Message Broker** | RabbitMQ (amqplib) — async event-driven communication |
| **Auth** | JWT (jsonwebtoken) + HttpOnly cookies + token blacklisting |
| **Password Hashing** | bcrypt |
| **Gateway/Proxy** | express-http-proxy |

## Service Details

### Gateway (`gateway/`)
- Entry point on port **3000**
- Proxies requests: `/user/*` → user service, `/captain/*` → captain service, `/ride/*` → ride service
- No business logic — pure routing

### User Service (`user/`) — Port 3001
- **Auth:** Register, login, logout, profile (JWT in HttpOnly cookie)
- **Token Blacklisting:** Logout stores token in `blacklisttoken` collection
- **Events:** Long-polls for `ride-accepted` events via RabbitMQ

### Captain Service (`captain/`) — Port 3002
- **Auth:** Register, login, logout, profile
- **Availability Toggle:** Drivers can go online/offline
- **Ride Matching:** Long-polls for `new-ride` events; receives ride requests via RabbitMQ

### Ride Service (`ride/`) — Port 3003
- **Create Ride:** User requests ride → publishes `new-ride` to RabbitMQ
- **Accept Ride:** Captain accepts → updates status, publishes `ride-accepted` to RabbitMQ
- **Cross-Service Auth:** Validates JWT by calling user/captain service `/profile` endpoints via HTTP

## Communication Patterns

| Pattern | Use Case |
|---------|----------|
| **Synchronous (HTTP)** | Gateway → Services; Ride Service → User/Captain profile verification |
| **Asynchronous (RabbitMQ)** | Ride created → `new-ride` queue → Captain notified; Ride accepted → `ride-accepted` queue → User notified |

## What I Learned

Building this taught me practical microservices concepts:

1. **Service Isolation** — Each service owns its data, models, and DB connection. One service restart doesn't break others.
2. **Async Communication** — RabbitMQ decouples services. Ride service doesn't need to know which captain gets the ride.
3. **Gateway Pattern** — Single client entry point hides internal topology and ports.
4. **Distributed Auth** — JWT verification across services; token blacklisting for logout; ride service validates tokens by calling other services.
5. **Long Polling** — Captains wait for rides (`waitForNewRide`); users wait for acceptance (`acceptedRide`) — simple real-time feel without WebSockets.

## Project Structure (per service)

```
service/
├── app.js                 # Express setup, routes, middleware
├── server.js              # HTTP server entry point
├── controllers/           # Request handlers
├── models/                # Mongoose schemas
├── routes/                # Route definitions
├── middleware/            # Auth middleware
├── service/rabbit.js      # RabbitMQ connect/publish/subscribe
├── db/db.js               # MongoDB connection
└── package.json
```

## Running Locally

### Prerequisites
- Node.js ≥ 18
- MongoDB (local or Atlas URI)
- RabbitMQ (local or cloud URL)

### Environment Variables
Create `.env` in **each** service folder (`gateway/`, `user/`, `captain/`, `ride/`):

```env
# user/, captain/, ride/
MONGODB_URI=mongodb://localhost:27017/<service-name>
RABBIT_URL=amqp://localhost
JWT_SECRET=your-super-secret-key
PORT=3001  # 3001 user, 3002 captain, 3003 ride

# gateway/
PORT=3000
```

### Start Services (4 terminals)
```bash
# Terminal 1 - Gateway
cd gateway && npm install && node app.js

# Terminal 2 - User Service
cd user && npm install && node server.js

# Terminal 3 - Captain Service
cd captain && npm install && node server.js

# Terminal 4 - Ride Service
cd ride && npm install && node server.js
```

Gateway runs on `http://localhost:3000` — all client requests go through it.

## API Endpoints (via Gateway)

| Method | Endpoint | Service | Auth |
|--------|----------|---------|------|
| POST | `/user/register` | User | ❌ |
| POST | `/user/login` | User | ❌ |
| GET | `/user/logout` | User | ✅ |
| GET | `/user/profile` | User | ✅ |
| GET | `/user/accepted-ride` | User | ✅ (long-poll) |
| POST | `/captain/register` | Captain | ❌ |
| POST | `/captain/login` | Captain | ❌ |
| GET | `/captain/logout` | Captain | ✅ |
| GET | `/captain/profile` | Captain | ✅ |
| GET | `/captain/toggle-availability` | Captain | ✅ |
| GET | `/captain/wait-for-ride` | Captain | ✅ (long-poll) |
| POST | `/ride/create` | Ride | ✅ (user) |
| GET | `/ride/accept` | Ride | ✅ (captain) |

## Future Improvements (Not in Scope)

This is a learning project — intentionally kept simple. Things I'd add next:
- WebSocket support (Socket.io) instead of long-polling
- Redis for caching / rate limiting / distributed locking
- Docker Compose for one-command startup
- Unit/integration tests
- API documentation (Swagger)
- Proper error handling & logging (Winston/Pino)
- CI/CD pipeline

---

Built while learning system design and microservices patterns. The goal was understanding *how* and *why* — not production readiness.