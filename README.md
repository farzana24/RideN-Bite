# RideN-Bite

RideN-Bite is a full-stack food ordering and delivery platform for customers, restaurants, delivery riders, and platform administrators. It combines restaurant discovery, menu and cart management, order fulfillment, live order and rider updates, COD handling, and role-specific dashboards in one application.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-19-20232A?logo=react)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)](https://www.postgresql.org/)

## Features

### Customer

- Browse approved, open restaurants and search their menus
- View restaurant details, menu categories, distance, and reviews
- Manage a persistent cart and saved favorite restaurants
- Save multiple delivery addresses with a default location
- Place online or cash-on-delivery orders
- Track active order status and rider location in real time
- Cancel eligible orders and review completed deliveries
- Manage customer profile and account settings

### Restaurant

- Create a restaurant storefront and wait for administrator approval
- Open or close the restaurant and control general settings
- Create, update, and remove menu items
- Accept and manage the order lifecycle
- View earnings, payout history, analytics, and operational alerts
- Receive real-time notifications for new orders

### Rider

- Apply with vehicle and document information
- Wait for administrator approval before receiving deliveries
- Browse and accept available deliveries
- Update pickup and delivery status
- Share live location with customers
- Track earnings and delivery history
- Manage a wallet, including cash-on-delivery transfers

### Admin

- Monitor platform KPIs and recent orders
- Approve, reject, or suspend restaurants and riders
- Manage users and account status
- View, cancel, reassign, and update orders
- Export analytics and platform data
- Review platform notifications

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router, Tailwind CSS |
| UI | Radix UI, Lucide icons, Recharts, Framer Motion, Leaflet |
| State and validation | Zustand, Zod |
| API client | Axios |
| Real-time | Socket.IO |
| Backend | Node.js, Express 5, TypeScript |
| Database | PostgreSQL |
| ORM | Prisma 7 |
| Authentication | JWT access and refresh tokens, bcrypt |
| Media | Cloudinary |
| Payments | SSLCommerz |
| Email | Nodemailer |
| Testing | Vitest, Testing Library, Jest |

## Architecture

```text
ridenbite_previous/
├── client/                 # React/Vite frontend
│   ├── public/             # Public static assets
│   └── src/
│       ├── admin/          # Administrator application
│       ├── customer/       # Customer application
│       ├── restaurant/     # Restaurant application
│       ├── rider/          # Rider application
│       ├── context/        # Authentication context
│       ├── api/            # Axios API client
│       ├── services/       # Socket.IO client
│       └── components/     # Shared components
├── server/                 # Express/TypeScript API
│   ├── prisma/             # Prisma schema, migrations, and seed
│   └── src/
│       ├── controllers/    # HTTP request handlers
│       ├── routes/         # Express route definitions
│       ├── services/       # Domain and integration logic
│       ├── middleware/     # Auth and upload middleware
│       └── lib/            # Prisma database setup
├── docs/                   # Historical implementation and API notes
└── migrations/             # Additional migration artifacts
```

## Prerequisites

- Node.js 20.19 or newer
- npm
- PostgreSQL 14 or newer
- A Cloudinary account for image uploads
- SSLCommerz sandbox credentials for online payment testing
- SMTP credentials for optional email notifications

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/farzana24/ridenbite_previous.git
cd ridenbite_previous
```

### 2. Configure PostgreSQL

Create a PostgreSQL database:

```sql
CREATE DATABASE ridenbite;
```

### 3. Configure the backend

```bash
cd server
cp .env.example .env
npm install
npx prisma generate
npx prisma migrate deploy
npm run seed
```

On Windows PowerShell, copy the environment file with:

```powershell
Copy-Item .env.example .env
```

Update `server/.env` with your database and service credentials before starting the server.

### 4. Configure and start the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

The frontend is served by Vite at `http://localhost:3000`.

### 5. Start the backend

Open a third terminal:

```bash
cd server
npm run server
```

The API and Socket.IO server run at `http://localhost:4000`.

## Environment Variables

Create `server/.env` using `server/.env.example` as the template.

```dotenv
# PostgreSQL
DATABASE_URL="postgresql://user:password@localhost:5432/ridenbite?schema=public"

# Authentication
JWT_SECRET="replace-with-a-long-random-secret"
JWT_REFRESH_SECRET="replace-with-a-different-random-secret"

# Application URLs
PORT="4000"
NODE_ENV="development"
CLIENT_URL="http://localhost:3000"
SERVER_URL="http://localhost:4000"

# Cloudinary
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"

# Email (optional)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="587"
SMTP_SECURE="false"
SMTP_USER="your-email@example.com"
SMTP_PASS="your-app-password"
EMAIL_FROM="RideN'Bite <noreply@ridenbite.com>"

# SSLCommerz (optional for online payment)
SSLCOMMERZ_STORE_ID="your-store-id"
SSLCOMMERZ_STORE_PASSWORD="your-store-password"
SSLCOMMERZ_IS_SANDBOX="true"
```

Use strong, independent secrets in production. Do not commit `.env` or real credentials.

## Seeded Development Accounts

Running `npm run seed` creates the following development accounts:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@ridenbite.com` | `123456` |
| Restaurant | `restaurant@ridenbite.com` | `123456` |
| Customer | `customer1@example.com` | `123456` |
| Customer | `customer2@example.com` | `123456` |
| Customer | `customer3@example.com` | `123456` |

These credentials are for local development only. Change or remove seed accounts before production deployment.

## Available Scripts

### Frontend

Run these commands from `client/`:

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build the production bundle |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest once |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run test:coverage` | Run tests with coverage |

### Backend

Run these commands from `server/`:

| Command | Description |
|---|---|
| `npm run server` | Start the API with Nodemon |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run the compiled server |
| `npm run lint` | Lint backend TypeScript |
| `npm test` | Run Jest tests |
| `npm run prisma:studio` | Open Prisma Studio |
| `npm run seed` | Seed development data |

## API Overview

The API is mounted under these route groups:

| Base route | Purpose |
|---|---|
| `/api/auth` | Registration, login, and password changes |
| `/api/customer` | Restaurants, orders, addresses, favorites, reviews, and profiles |
| `/api/restaurant` | Menu, order, earnings, analytics, and account management |
| `/api/rider` | Deliveries, location, wallet, earnings, and rider profile |
| `/api/admin` | Dashboard, users, restaurants, riders, orders, analytics, and notifications |
| `/api/payment` | SSLCommerz payment initiation and callbacks |

Protected routes require:

```http
Authorization: Bearer <access-token>
```

Use `server/src/routes/` as the source of truth for the current endpoint set.

## Real-Time Events

Socket.IO is used for:

- Customer order status updates
- Restaurant new-order notifications
- Rider assignment notifications
- Rider location broadcasts
- Restaurant open/closed status updates
- Delivery room join and leave operations
- Notification acknowledgements

Socket connections require a valid JWT access token in `auth.token`.

## Database Changes

Generate the Prisma client and apply migrations after schema changes:

```bash
cd server
npx prisma generate
npx prisma migrate dev --name <change-description>
```

Use `npx prisma migrate deploy` for existing or production databases.

## Production Notes

- Generate long, random `JWT_SECRET` and `JWT_REFRESH_SECRET` values.
- Configure PostgreSQL SSL and restricted database access.
- Replace localhost API and application URLs.
- Configure production CORS and Socket.IO origins.
- Serve the frontend over HTTPS.
- Point SSLCommerz callbacks at publicly reachable server URLs.
- Configure Cloudinary and SMTP credentials through secure environment variables.
- Run migrations before starting the production server.

## Testing

Frontend unit tests:

```bash
cd client
npm test
```

Backend tests:

```bash
cd server
npm test
```

## License

This project is licensed under the [MIT License](LICENSE).
