# Helper — Full-Stack Service Marketplace (Backend API)

[![Node.js Version](https://img.shields.io/badge/Node.js-%3E%3D18.0.0-339933?style=flat&logo=nodedotjs)](https://nodejs.org/)
[![Express Version](https://img.shields.io/badge/Express-5.2.1-000000?style=flat&logo=express)](https://expressjs.com/)
[![MongoDB Mongoose](https://img.shields.io/badge/MongoDB-Mongoose%209.6.3-47A248?style=flat&logo=mongodb)](https://mongoosejs.com/)
[![Redis](https://img.shields.io/badge/Redis-ioredis%206.0.0-DC382D?style=flat&logo=redis)](https://redis.io/)
[![BullMQ](https://img.shields.io/badge/Queue-BullMQ%206.3.4-FF6B6B?style=flat)](https://bullmq.io/)
[![Socket.io](https://img.shields.io/badge/Realtime-Socket.io%204.8.3-010101?style=flat&logo=socketdotio)](https://socket.io/)
[![License](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)

The official backend repository for **Helper**, a production-oriented, multi-vendor on-demand service marketplace connecting customers, certified service providers, and administrators. 

This repository contains the RESTful API engine, real-time WebSocket infrastructure, geospatial search services, BullMQ asynchronous job workers, and payment orchestration services that power the platform.

* **Live Client Application:** [https://helper-ten-kappa.vercel.app/](https://helper-ten-kappa.vercel.app/)
* **Frontend Repository:** *[https://github.com/MdTashinParwez/service](https://github.com/MdTashinParwez/service)*
* **Author / Maintainer:** [MdTashinParwez](https://github.com/MdTashinParwez) | [LinkedIn](https://www.linkedin.com/in/mdtashinparwez/)

---

## Table of Contents

- [Architectural Overview](#architectural-overview)
- [System Architecture Diagram](#system-architecture-diagram)
- [Key Engineering Features](#key-engineering-features)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation and Local Setup](#installation-and-local-setup)
- [Environment Variables](#environment-variables)
- [Available npm Scripts](#available-npm-scripts)
- [API Reference](#api-reference)
  - [Authentication and Users](#1-authentication--users-apiv1users)
  - [Provider Profiles](#2-providers-apiv1providers)
  - [Services & Geospatial Discovery](#3-services-apiv1services)
  - [Provider Availability & Slots](#4-provider-availability--slots-apiv1provider-availability)
  - [Booking Lifecycle Management](#5-bookings-apiv1booking)
  - [Payments & Razorpay Webhooks](#6-payments-apiv1payment)
  - [Categories](#7-categories-apiv1categories)
  - [Notifications](#8-notifications-apiv1notifications)
  - [Customer Reviews](#9-reviews-apiv1reviews)
  - [Administrative Control Plane](#10-admin-control-plane-apiv1admin)
  - [System Health](#11-health-checks-health)
- [Authentication & Security Architecture](#authentication--security-architecture)
- [Database Design & Indexing](#database-design--indexing)
- [Caching & Asynchronous Processing](#caching--asynchronous-processing)
- [Third-Party Integrations](#third-party-integrations)
- [Production Deployment Notes](#production-deployment-notes)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Architectural Overview

Helper is engineered around modular service layers, strict separation of concerns, and robust error management:

1. **RESTful Service Layer:** Built on **Express 5** supporting asynchronous route execution via an `asyncHandler` wrapper and a unified `apiError` / `ApiResponse` formatting structure.
2. **Persistence Layer:** Modeled with **Mongoose 9** over **MongoDB**, leveraging 2dsphere spatial indexes for geospatial range queries, compound uniqueness indexes for atomic booking slots, and multi-document ACID transactions for booking commitments.
3. **Caching & Rate Limiting:** Backed by **Redis** via `ioredis` to manage multi-tiered query caching (10-minute TTLs with selective cache invalidation on mutations) and sliding-window IP rate limiting.
4. **Background Job Queue:** Driven by **BullMQ** on Redis to decouple latency-sensitive transactional email dispatches and event processing from the main HTTP request-response thread.
5. **Real-Time Layer:** Handshake-authenticated **Socket.io** server tracking individual user rooms (`user:<userId>`) to deliver instant notifications for booking requests, confirmations, cancellations, and status transitions.

---

## System Architecture Diagram

```mermaid
flowchart TD
    Client["React / Vite Frontend\n(Live: helper-ten-kappa.vercel.app)"]

    subgraph Edge ["API Gateway & Middleware Layer"]
        CORS["CORS (Origin & Credentials Verification)"]
        RateLimit["Redis Sliding-Window Rate Limiter"]
        BodyParser["Express JSON / Raw Body (Webhooks)"]
        CookieAuth["Cookie Parser & JWT Verifier"]
        Timer["API Request Duration Logger"]
    end

    subgraph Core ["Express Application Core (src/app.js)"]
        UserCtrl["User & Auth Controller"]
        ProvCtrl["Provider Controller"]
        ServCtrl["Service Controller (Geo Search)"]
        BookCtrl["Booking & Slot Engine"]
        PayCtrl["Payment & Webhook Controller"]
        CatCtrl["Category Controller"]
        NotifCtrl["Notification Controller"]
        AdminCtrl["Admin Control Plane Controller"]
    end

    subgraph Storage ["Databases & In-Memory Store"]
        MongoDB[("MongoDB 6+\n(ACID Transactions, 2dsphere, Compound Indexes)")]
        RedisStore[("Redis 6+\n(Query Cache, Rate Limits, BullMQ Broker)")]
    end

    subgraph Background ["Async Workers & External Services"]
        BullWorker["BullMQ Worker (notification.worker.js)"]
        CloudinaryCDN["Cloudinary Media API"]
        RazorpayGateway["Razorpay Payments Engine"]
        ResendMail["Resend Email Dispatcher"]
        SocketIO["Socket.io Server (Real-Time Rooms)"]
    end

    Client -->|HTTPS / REST API| CORS
    Client <-->|WSS / Socket.io| SocketIO
    
    CORS --> RateLimit --> BodyParser --> CookieAuth --> Timer
    Timer --> Core

    Core --> MongoDB
    Core --> RedisStore
    Core -->|Media Uploads| CloudinaryCDN
    Core -->|Order Creation| RazorpayGateway
    Core -->|Queue Email Job| RedisStore
    Core -->|Emit Room Event| SocketIO

    RazorpayGateway -->|Signed Webhook Event| PayCtrl
    RedisStore -->|Pop Job| BullWorker
    BullWorker -->|Transactional HTML Email| ResendMail
```

---

## Key Engineering Features

* **Dual-Token Authentication Pipeline:** Secure access token (short TTL) and refresh token (long TTL) rotation stored via HTTP-only, secure cookies with fallback support for `Authorization: Bearer <token>` headers.
* **Role-Based Access Control (RBAC):** Strict route guards enforcing hierarchical permission sets (`customer`, `provider`, `admin`).
* **Automated Provider Onboarding:** Two-step application lifecycle where customers apply with business details and identity documents; administrators review applications, approve credentials, and programmatically elevate user roles.
* **Geospatial Proximity Service Engine:** MongoDB `$geoNear` aggregation pipeline querying services within dynamic metric radiuses based on coordinates (`[longitude, latitude]`).
* **Conflict-Free Slot Allocation Engine:** Granular 30-minute booking slot generation (`generateBookingSlots`) combined with atomic MongoDB transaction reservation and unique compound indexing (`provider + slotStart`) preventing double bookings under high concurrency.
* **Integrated Payment Gateway & Webhook Reconciliation:** Razorpay order generation and cryptographic HMAC-SHA256 signature verification alongside a dedicated raw-body webhook listener handling `payment.captured` and `payment.failed`.
* **Multi-Layer Cache Invalidation:** Automatic Redis cache purging on service and category mutations to prevent stale data dissemination.
* **Auditable Administration Panel:** Centralized oversight dashboard tracking system-wide metrics, service moderation, booking override cancellations, and an append-only `AdminLog` audit log.

---

## Technology Stack

| Domain | Technology | Purpose |
| :--- | :--- | :--- |
| **Runtime** | Node.js (v18+) | Server-side JavaScript execution environment (`"type": "module"`) |
| **Framework** | Express.js 5.2.1 | Core HTTP routing and middleware framework |
| **Database** | MongoDB 6+ | Primary NoSQL document datastore |
| **ODM** | Mongoose 9.6.3 | Schema definition, validation, and transaction management |
| **Cache & Broker** | Redis 6+ / ioredis 6.0.0 | High-throughput in-memory caching and message brokerage |
| **Queueing** | BullMQ 6.3.4 | Distributed asynchronous job scheduling and worker queue |
| **Real-Time** | Socket.io 4.8.3 | Bi-directional WebSocket communication with room multiplexing |
| **Security & Auth** | JSON Web Tokens (`jsonwebtoken`) & `bcryptjs` | Stateless session tokens and cryptographic password hashing |
| **File Handling** | Multer 2.1.1 & Cloudinary 2.10.0 | Multipart form-data parsing and managed cloud asset storage |
| **Payments** | Razorpay 2.9.8 | Payment intent creation, order handling, and HMAC verification |
| **Email** | Resend 6.26.0 | Transactional delivery using semantic HTML templates |
| **Tooling** | Nodemon, Prettier, Autocannon | Development reloading, code style enforcement, and HTTP benchmarking |

---

## Repository Structure

```text
backend/
├── public/
│   └── temp/                        # Ephemeral scratch storage for file uploads
├── src/
│   ├── config/
│   │   └── rateLimit.config.js      # Sliding-window rate limit definitions
│   ├── constants.js                 # System constants (e.g., DB_NAME)
│   ├── controllers/
│   │   ├── admin.controller.js      # Administrative oversight & audit engine
│   │   ├── booking.controller.js    # Booking lifecycle & transaction workflow
│   │   ├── category.controller.js   # Service category CRUD & Redis invalidation
│   │   ├── notification.controller.js # In-app notification management
│   │   ├── payment.controller.js    # Razorpay order, verification & webhooks
│   │   ├── provider.controller.js   # Provider verification & profile endpoints
│   │   ├── ProviderAvailability.controller.js # Slot generation & availability rules
│   │   ├── review.controller.js     # Post-service customer reviews & ratings
│   │   ├── service.controller.js    # Service catalogs, filtering & $geoNear queries
│   │   └── user.controller.js       # Authentication, session tokens & user profiles
│   ├── db/
│   │   └── index.js                 # MongoDB connection logic via Mongoose
│   ├── emails/
│   │   ├── auth/                    # Account confirmation & password reset templates
│   │   ├── booking/                 # Lifecycle notification templates (Accepted/Rejected/etc.)
│   │   └── layouts/                 # Responsive HTML base email layout wrapper
│   ├── middlewares/
│   │   ├── auth.middleware.js       # JWT extraction from cookies/headers & validation
│   │   ├── error.middleware.js      # Centralized error handler (Cast, Validation, Duplicate, JWT)
│   │   ├── multer.middleware.js     # Disk storage engine for multipart/form-data
│   │   ├── rateLimiter.middleware.js# Redis-backed sliding-window rate limiting middleware
│   │   ├── requestTimer.middleware.js # High-resolution execution timing logger
│   │   ├── role.middleware.js       # RBAC authorization guard (customer/provider/admin)
│   │   └── validation.middleware.js # Express request validation wrapper
│   ├── models/
│   │   ├── admin.model.js           # Admin action audit trail (AdminLog) schema
│   │   ├── booking.model.js         # Booking records, status tracking & cancellation
│   │   ├── BookingSlot.model.js     # Atomic provider slot reservation documents
│   │   ├── category.model.js        # Service taxonomy & nested subcategories
│   │   ├── notification.model.js    # Persistent user notification documents
│   │   ├── payment.model.js         # Payment records, order IDs & transaction details
│   │   ├── provider.model.js        # Business profiles, verification status & metrics
│   │   ├── ProviderAvailability.model.js # Weekly availability windows
│   │   ├── review.model.js          # Rating scores, breakdown criteria & comments
│   │   ├── service.model.js         # Service catalog with GeoJSON coordinates
│   │   └── user.model.js            # User accounts, hashed credentials & token helpers
│   ├── queues/
│   │   └── notification.queue.js    # BullMQ queue producer definition
│   ├── routes/
│   │   ├── admin.routes.js          # Administrative control plane endpoints
│   │   ├── booking.routes.js        # Customer & provider booking lifecycle routes
│   │   ├── category.routes.js       # Category taxonomy endpoints
│   │   ├── health.routes.js         # Redis and service health probes
│   │   ├── notification.routes.js   # Notification polling and read-state routes
│   │   ├── payment.routes.js        # Checkout, verification, and webhook routes
│   │   ├── provider.routes.js       # Provider onboarding and profile routes
│   │   ├── ProviderAvailability.routes.js # Availability schedule & dynamic slot routes
│   │   ├── review.routes.js         # Customer review management routes
│   │   ├── service.routes.js        # Service listing, creation & geospatial search
│   │   └── user.routes.js           # Authentication, profile & avatar routes
│   ├── utils/
│   │   ├── apiError.js              # Standardized operational Error class extension
│   │   ├── apiResponse.js           # Consistent JSON response envelope class
│   │   ├── asyncHandler.js          # Promise resolution wrapper for async handlers
│   │   ├── cloudinary.js            # Cloudinary upload client and cleanup routines
│   │   ├── providerAvailabilty.utils.js # Math utilities for time string / minute conversions
│   │   ├── razorpay.js              # Razorpay SDK initialization
│   │   ├── redis.js                 # Global ioredis connection client
│   │   ├── resend.js                # Resend client instance
│   │   ├── sendEmail.js             # Email transmission helper via Resend
│   │   └── validation.js            # Common regex, ObjectId, and string validators
│   ├── validators/                  # Domain-specific request schema validators
│   ├── workers/
│   │   └── notification.worker.js   # BullMQ worker processing notification queue jobs
│   ├── app.js                       # Express app configuration & middleware pipeline
│   └── index.js                     # HTTP server initialization, Socket.io & DB bootstrapping
├── .gitignore
├── package.json
└── README.md
```

---

## Prerequisites

Ensure your host environment meets the following specifications before running the service:

* **Node.js:** v18.0.0 or higher
* **npm:** v9.0.0 or higher
* **MongoDB:** v6.0 or higher *(Note: A MongoDB Replica Set is required for multi-document ACID transactions used by the booking engine)*
* **Redis:** v6.2 or higher *(Running locally or managed via cloud like Upstash / Redis Enterprise)*
* **Cloud Accounts:**
  * [Cloudinary](https://cloudinary.com/) (Asset uploads)
  * [Razorpay](https://razorpay.com/) (Payment processing)
  * [Resend](https://resend.com/) (Transactional emails)

---

## Installation and Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/MdTashinParwez/allservices.git
cd allservices/backend
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Local Scratch Directory
Ensure the local temporary upload directory exists:
```bash
mkdir -p public/temp
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory:
```bash
cp .env.example .env # or create .env manually
```
Populate all required variables as defined in the [Environment Variables](#environment-variables) section below.

### 5. Launch the Development Server
```bash
npm run dev
```
The server will bind to the designated port (default: `8000`), initialize the Socket.io WebSocket engine, verify Redis connectivity, and establish the Mongoose connection to MongoDB.

---

## Environment Variables

All variables are read at runtime via `dotenv/config`. Never commit real credentials to version control.

| Variable Name | Required | Default / Example | Purpose |
| :--- | :---: | :--- | :--- |
| `PORT` | Optional | `8000` | Port for the HTTP server to bind to |
| `NODE_ENV` | Optional | `development` | Operating environment (`development` / `production`) |
| `CORS_ORIGIN` | **Required** | `http://localhost:5173` | Allowed client origin for CORS and Socket.io *(No trailing slash)* |
| `MONGODB_URI` | **Required** | `mongodb://localhost:27017` | MongoDB connection URI string |
| `ACCESS_TOKEN_SECRET` | **Required** | `your_access_token_secret_min_32_chars` | Secret key used to sign and verify JWT access tokens |
| `ACCESS_TOKEN_EXPIRES_IN` | **Required** | `1d` | Expiration window for access tokens (e.g., `15m`, `1d`) |
| `REFRESH_TOKEN_SECRET` | **Required** | `your_refresh_token_secret_min_32_chars` | Secret key used to sign and verify JWT refresh tokens |
| `REFRESH_TOKEN_EXPIRES_IN` | **Required** | `10d` | Expiration window for refresh tokens (e.g., `7d`, `30d`) |
| `REDIS_URL` | **Required** | `redis://localhost:6379` | Connection URI string for the Redis instance |
| `CLOUDINARY_CLOUD_NAME` | **Required** | `demo_cloud` | Cloudinary cloud identifier |
| `CLOUDINARY_API_KEY` | **Required** | `123456789012345` | Cloudinary access API key |
| `CLOUDINARY_API_SECRET` | **Required** | `abcdefghijklmnopqrstuvwxyz12345` | Cloudinary access API secret |
| `RAZORPAY_KEY_ID` | **Required** | `rzp_test_YourKeyId` | Razorpay public key ID |
| `RAZORPAY_KEY_SECRET` | **Required** | `your_razorpay_secret` | Razorpay private API key secret |
| `RAZORPAY_WEBHOOK_SECRET` | **Required** | `your_webhook_signing_secret` | Secret configured in Razorpay dashboard to verify webhooks |
| `RESEND_API_KEY` | **Required** | `re_123456789_abcdefg` | API token for Resend transactional email transmission |

---

## Available npm Scripts

As declared in `package.json`:

```bash
# Start development server with live reload and automatic dotenv loading
npm run dev

# Start production server with automatic dotenv loading
npm start
```

---

## API Reference

All application endpoints are versioned under `/api/v1` (with the exception of `/health`).

### 1. Authentication & Users (`/api/v1/users`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/register` | Public | Register new customer account (`avatar` file, `username`, `email`, `password`, `phone`) |
| `POST` | `/login` | Public | Authenticate user via email/phone and password; sets access & refresh cookies |
| `POST` | `/logout` | JWT | Invalidate refresh token and clear session cookies |
| `POST` | `/refresh-token` | Public | Exchange refresh token for fresh access and refresh token pair |
| `POST` | `/change-password` | JWT | Rotate account password using old password verification |
| `POST` | `/current-user` | JWT | Retrieve current authenticated user profile object |
| `PATCH` | `/update-account` | JWT | Update account attributes (`username`, `email`, `phone`) |
| `PATCH` | `/avatar` | JWT | Upload and replace profile avatar image on Cloudinary |

### 2. Providers (`/api/v1/providers`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/` | JWT | Submit provider onboarding application with identity document |
| `GET` | `/all` | Public | Paginated list of approved providers with category filtering and text search |
| `GET` | `/status` | JWT | Inspect verification and approval status of user's provider application |
| `GET` | `/me` | JWT (Provider) | Retrieve authenticated provider profile with metrics |
| `GET` | `/:id` | JWT | Fetch detailed public profile of an approved provider |
| `PATCH` | `/profile` | JWT (Provider) | Update business profile details (`businessName`, `description`, `category`) |
| `PATCH` | `/documents` | JWT (Provider) | Upload updated identity documents to Cloudinary |

### 3. Services (`/api/v1/services`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/` | JWT (Provider) | Create new service catalog offering (supports up to 5 image uploads) |
| `GET` | `/all` | Public | Paginated service search with multi-parameter filtering & 10-minute Redis cache |
| `GET` | `/nearby` | Public | Geospatial search using coordinates (`longitude`, `latitude`, `radius` in km) |
| `GET` | `/my-services` | JWT (Provider) | Retrieve all services owned by the authenticated provider |
| `GET` | `/:id` | Public | Retrieve detailed service specifications by ID |
| `PATCH` | `/:id` | JWT (Provider) | Update service attributes and replace asset images |
| `DELETE`| `/:id` | JWT (Provider) | Remove service offering and decrement category service counter |

### 4. Provider Availability & Slots (`/api/v1/provider-availability`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/` | JWT | Create weekly availability window (`dayOfWeek`: 0–6, `startTime`, `endTime`) |
| `GET` | `/` | JWT | Retrieve configured availability windows for authenticated provider |
| `PATCH` | `/:availabilityId` | JWT | Update schedule window hours and status |
| `DELETE`| `/:availabilityId` | JWT | Remove availability window |
| `GET` | `/slots` | JWT | Calculate dynamic 30-min available booking slots for service on given date |

### 5. Bookings (`/api/v1/booking`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/` | JWT (Customer) | Atomically reserve slots and book service via MongoDB transaction |
| `GET` | `/my-bookings` | JWT (Customer) | Retrieve paginated history of customer bookings |
| `GET` | `/provider` | JWT | Retrieve paginated queue of provider bookings by status |
| `GET` | `/:id` | JWT | Retrieve single booking record (Authorized customer or provider only) |
| `PATCH` | `/:id/accept` | JWT (Provider) | Transition booking status to `accepted` (Dispatches notifications) |
| `PATCH` | `/:id/reject` | JWT (Provider) | Reject pending request, record reason, and free allocated slots |
| `PATCH` | `/:id/start` | JWT (Provider) | Transition accepted booking to `in-progress` |
| `PATCH` | `/:id/complete`| JWT (Provider) | Mark booking as `completed`, release slots, and credit provider metrics |
| `PATCH` | `/:id/cancel` | JWT (Customer) | Customer cancellation with slot release and provider notification |

### 6. Payments (`/api/v1/payment`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/` | JWT (Customer) | Create Razorpay payment order for booking |
| `GET` | `/my-payments` | JWT (Customer) | Retrieve paginated customer payment transaction logs |
| `GET` | `/:id` | JWT | Retrieve specific payment transaction details |
| `PATCH` | `/:id/verify` | JWT (Customer) | Cryptographically verify Razorpay signature and mark payment/booking completed |
| `PATCH` | `/:id/failed` | JWT (Customer) | Mark transaction record as failed with descriptive failure reason |
| `POST` | `/webhook` | Public | Raw-body Razorpay webhook receiver verifying `x-razorpay-signature` |

### 7. Categories (`/api/v1/categories`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | Public | List all active categories; cached in Redis under `categories:all` |
| `POST` | `/` | JWT | Create new service category with automatic slug computation |
| `PATCH` | `/:id` | JWT | Update category details and invalidate Redis category cache |

### 8. Notifications (`/api/v1/notifications`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | JWT | Paginated list of notifications for the authenticated user |
| `GET` | `/:id` | JWT | Retrieve single notification document |
| `PATCH` | `/:id/read` | JWT | Mark a specific notification document as read |
| `PATCH` | `/read-all` | JWT | Bulk-update all unread notifications for current user to read |

### 9. Reviews (`/api/v1/reviews`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/` | JWT (Customer) | Submit review and numeric rating for a completed, paid booking |
| `GET` | `/my-reviews` | JWT (Customer) | List all reviews submitted by the authenticated customer |
| `GET` | `/:id` | JWT | Fetch specific review by ID |
| `PATCH` | `/:id` | JWT (Customer) | Update review text or ratings; sets `isEdited: true` |
| `DELETE`| `/:id` | JWT (Customer) | Delete submitted review and reset booking review state |

### 10. Admin Control Plane (`/api/v1/admin`)

*All administrative routes enforce `verifyJWT` and `authorizeRoles("admin")`.*

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/dashboard/stats` | Aggregated system metrics (Users, Providers, Services, Bookings, Revenue) |
| `GET` | `/providers/applications` | Review incoming provider onboarding applications |
| `GET` | `/providers/:id` | Inspect provider documentation and metrics |
| `PATCH` | `/providers/:id/approve` | **Approve provider**, elevate user role to `provider`, and emit notifications |
| `PATCH` | `/providers/:id/reject` | Reject provider application with documented audit reason |
| `PATCH` | `/providers/:id/toggle-status` | Suspend or reactivate provider; deactivates linked services when suspended |
| `GET` | `/users` | Paginated search and filtering across all user accounts |
| `GET` | `/users/:id` | Deep user profile inspection (linked bookings, payments, and provider profile) |
| `PATCH` | `/users/:id/role` | Rotate user roles (`customer`, `provider`, `admin`) with self-lockout prevention |
| `DELETE`| `/users/:id` | Delete user account with cascaded provider/service cleanup |
| `GET` | `/services` | Manage all platform services (active and inactive) |
| `PATCH` | `/services/:id/toggle-status` | Activate or deactivate service with automatic Redis cache eviction |
| `DELETE`| `/services/:id` | Permanently delete service and adjust category service counts |
| `GET` | `/bookings` | Global booking logs with status and date-range filters |
| `GET` | `/bookings/recent` | Real-time feed of recent platform booking events |
| `GET` | `/bookings/:id` | Comprehensive booking inspection |
| `PATCH` | `/bookings/:id/cancel` | Force-cancel booking, release slot locks, and alert both parties |
| `POST` | `/categories` | Create category with optional image upload to Cloudinary |
| `GET` | `/categories` | Comprehensive category inspection including inactive categories |
| `GET` | `/categories/:id` | Inspect category metrics and active service counters |
| `PATCH` | `/categories/:id` | Update category taxonomy and clear Redis cache |
| `DELETE`| `/categories/:id` | Remove category with linked service safeguards |
| `GET` | `/logs` | View append-only administrative audit trail (`AdminLog`) |

### 11. Health Checks (`/health`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | Public | Ping Redis connectivity and report server operational health |

---

## Authentication & Security Architecture

1. **Dual-Token JWT Pipeline:**
   * **Access Token:** Short-lived payload containing user ID, username, email, and role signed with `ACCESS_TOKEN_SECRET`.
   * **Refresh Token:** Long-lived payload signed with `REFRESH_TOKEN_SECRET`, stored in the database (`User.refreshToken`), and validated upon rotation requests.
2. **Cookie Attributes:**
   * Cookies are configured with `httpOnly: true` (mitigating XSS theft), `secure: true` (HTTPS enforcement), and `sameSite: "none"` for cross-site browser compliance.
3. **Password Security:**
   * Passwords are salted and hashed with `bcryptjs` using 10 rounds inside Mongoose pre-save hooks.
4. **Rate Limiting:**
   * Redis-backed sliding window intercepts endpoints (Login: 5 req/min; Registration: 5 req/hr; Password Reset: 3 req/hr; Password Change: 5 req/15min) to prevent brute-force attacks.
5. **Cryptographic Webhook Validation:**
   * Razorpay payments are validated by calculating an HMAC-SHA256 digest of the request payload against `RAZORPAY_KEY_SECRET` and `RAZORPAY_WEBHOOK_SECRET`.

---

## Database Design & Indexing

The MongoDB database layer is optimized for high query volumes and data integrity:

* **Geospatial Proximity:** `serviceSchema.index({ location: "2dsphere" })` allows millisecond-level calculation of nearby services via spherical geometry queries.
* **Service Discovery Composite Indexes:**
  * `{ isActive: 1, createdAt: -1 }`
  * `{ isActive: 1, category: 1, createdAt: -1 }`
  * `{ isActive: 1, serviceType: 1, createdAt: -1 }`
  * `{ isActive: 1, price: 1 }`
* **Concurrency Protection (Double-Booking Prevention):**
  * `bookingSlotSchema.index({ provider: 1, slotStart: 1 }, { unique: true })` ensures that even during concurrent booking submissions, duplicate slot claims fail at the database level with code `11000`.
* **Atomic Transactions:** Booking operations execute inside `session.withTransaction()` blocks spanning `Booking.create()` and `BookingSlot.insertMany()`.

---

## Caching & Asynchronous Processing

### Redis Query Caching
To maintain high performance on reads:
* Public service catalog queries (`/api/v1/services/all`) are serialized and cached in Redis with a 10-minute TTL (`EX 600`).
* Public categories (`/api/v1/categories`) are stored under `categories:all`.
* Whenever a service or category is created, updated, or deleted, the corresponding cache keys are invalidated via `redisClient.del()`.

### Asynchronous Queue & Workers
Heavy processing operations are offloaded to **BullMQ**:
* **Producer:** `notificationQueue.add(jobName, payload)` pushes tasks to Redis with automatic retry configurations (3 attempts, fixed 2000ms backoff).
* **Worker:** `notification.worker.js` consumes tasks independently, rendering HTML layouts (`welcomeEmail`, `bookingCreatedEmail`, `bookingAcceptedEmail`, `bookingCancelledEmail`, `bookingCompletedEmail`) and dispatching them via the **Resend** transactional API without blocking HTTP responses.

---

## Third-Party Integrations

* **Cloudinary:** Used for multipart media uploads. Incoming files are written to `./public/temp` by Multer, uploaded to Cloudinary, and the local file is subsequently cleaned up.
* **Razorpay:** Order creation and payment intent management. Payments require verification via cryptographic HMAC signatures prior to booking status updates.
* **Resend:** Transactional email delivery service consuming clean, responsive HTML email components.
* **Socket.io:** Integrated into the core Node.js HTTP server. Client sockets authenticate using JWT cookies during the handshake phase and join isolated user rooms (`user:<userId>`) for instant notifications.

---

## Production Deployment Notes

When deploying this backend service to cloud platforms (such as Render, Railway, AWS ECS, or DigitalOcean):

1. **Proxy Configuration:**
   * If deploying behind a reverse proxy (e.g., Cloudflare, Render, AWS ALB), ensure `app.set("trust proxy", 1)` is enabled in `src/app.js` to ensure secure cookie transport and accurate client IP extraction for the rate limiter.
2. **MongoDB Replica Set:**
   * Multi-document transactions (`session.withTransaction()`) require a MongoDB replica set. Use MongoDB Atlas or initialize a replica set on your self-hosted instances.
3. **CORS Configuration:**
   * Set `CORS_ORIGIN` to the exact protocol and hostname of your deployed frontend without a trailing slash (e.g., `https://helper-ten-kappa.vercel.app`).
4. **Cross-Site Cookies in Production:**
   * When frontend and backend reside on distinct top-level domains (e.g., Vercel and Render), ensure cookies use `sameSite: "none"` and `secure: true`.

---

## Troubleshooting

### 1. MongoDB Transaction Error: `Transaction numbers are only allowed on a replica set member or mongos`
* **Cause:** MongoDB is running as a standalone node rather than a replica set.
* **Solution:** Convert your local MongoDB instance to a single-node replica set using `--replSet rs0` and running `rs.initiate()`, or connect to a MongoDB Atlas cluster.

### 2. BullMQ Error: `maxRetriesPerRequest must be set to null`
* **Cause:** An `ioredis` instance passed to BullMQ has default retry options enabled.
* **Solution:** Verify that the IORedis instance used by BullMQ initializes with `{ maxRetriesPerRequest: null }`.

### 3. Cookies Not Persisting in Browser
* **Cause:** Cross-origin cookie blocking or mismatched origins.
* **Solution:** Ensure your frontend requests specify `credentials: "include"` (Fetch) or `withCredentials: true` (Axios), and verify that `CORS_ORIGIN` matches the exact frontend URL without trailing slashes.

---

## License

This project is licensed under the **ISC License** as declared in `package.json`.

