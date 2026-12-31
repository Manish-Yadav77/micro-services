# Ride-Hailing Microservices Backend

I built this project to move beyond monolithic Node.js apps and actually understand how microservices talk to each other in practice. It's a basic ride-hailing backend split into separate, independent services communicating through an API gateway and a message broker.

Exploring this architecture was a great way to see the real trade-offs of distributed systems—especially how routing, authentication, and async communication work when everything isn't sitting inside one codebase.

## Architecture Overview

The repository is split into four separate Node.js applications, each with its own `package.json`, database connection, and logic:

* **Gateway (`gateway/`)** – Acts as the single entry point and proxies incoming requests to the right service.
* **User Service (`user/`)** – Handles user registration, login, JWT authentication, and token blacklisting.
* **Captain Service (`captain/`)** – Manages driver (captain) accounts, auth, and availability.
* **Ride Service (`ride/`)** – Manages ride creation and coordinates between users and captains.

```
micro-services-main/
├── captain/    # Driver service (Express, MongoDB, RabbitMQ)
├── gateway/    # API Gateway / reverse proxy
├── ride/       # Ride service (Express, MongoDB, RabbitMQ)
└── user/       # User service (Express, MongoDB, RabbitMQ)
```

## Tech Stack

* **Backend:** Node.js, Express
* **Database:** MongoDB (separate DB setups per service)
* **Message Broker:** RabbitMQ (`service/rabbit.js` for async event communication between services)
* **Auth:** JWT with middleware verification and token blacklisting models

## What I Learned

Building this from scratch helped me get hands-on with a few concepts that are hard to grasp just by reading about them:

1. **Service Isolation:** Splitting controllers, models, routes, and database connections so one service can change or restart without taking down the rest.
2. **Async Communication with RabbitMQ:** Setting up queues and passing messages between the `user`, `captain`, and `ride` services instead of relying only on direct HTTP calls.
3. **Gateway Routing:** Managing a single entry point for the client while keeping internal service ports hidden behind the gateway.
4. **Cross-Service Auth:** Handling JWT validation across independent services and managing logout/revocation with a `blacklisttoken` model.

## How I'll Use This Going Forward

This project gave me a solid mental model for designing scalable backends. Going forward, I plan to use these patterns whenever a feature genuinely needs to be decoupled—and just as importantly, I now have a better sense of *when* a monolith is enough and *when* splitting into services actually makes sense.

## Running Locally

Since each service is independent, you'll need to install dependencies and start them separately.

1. **Prerequisites:** Node.js, MongoDB, and RabbitMQ running locally (or via cloud URLs).
2. **Environment Variables:** Add a `.env` file inside `user/`, `captain/`, `ride/`, and `gateway/` with your MongoDB URI, RabbitMQ URL, JWT secret, and port numbers.
3. **Install & Run:** Open a terminal for each folder and run:

```bash
cd <service-name>   # gateway, user, captain, or ride
npm install
node server.js      # or app.js for gateway
```