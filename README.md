<div align="center">

# 🛒 Zshop

**Full-Stack Multi-Role E-Commerce Platform · Nx Monorepo**

Zshop is a full-stack, multi-role e-commerce platform built as an Nx monorepo. It connects customers, sellers, and administrators through separate web applications and a microservice-based API.

<p>
  <img src="https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Nx-Monorepo-143055?style=for-the-badge&logo=nx&logoColor=white" alt="Nx" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
</p>

<p>
  <a href="#-features">Features</a> •
  <a href="#-technology-stack">Tech Stack</a> •
  <a href="#-repository-structure">Structure</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-environment-variables">Env Vars</a> •
  <a href="#-running-the-application">Run Locally</a> •
  <a href="#-local-urls">URLs</a> •
  <a href="#-useful-commands">Commands</a>
</p>

</div>

## ✨ Features

<table width="100%">
  <tr>
    <th align="left" width="34%">🛍️ Customer storefront</th>
    <th align="left" width="33%">🏪 Seller portal</th>
    <th align="left" width="33%">🛡️ Admin portal</th>
  </tr>
  <tr>
    <td valign="top">
      <ul>
        <li>User registration, login, password recovery, and profile management</li>
        <li>Product browsing, search, categories, and product details</li>
        <li>Shopping cart and wishlist</li>
        <li>Stripe checkout and order history</li>
        <li>Shop following and product/shop analytics</li>
        <li>Real-time chat</li>
        <li>Personalized product recommendations</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li>Seller registration and shop creation</li>
        <li>Product and inventory management</li>
        <li>Discount code management</li>
        <li>Sales dashboard and analytics</li>
        <li>Stripe seller onboarding</li>
        <li>Real-time chat with customers</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li>Seller and product management</li>
        <li>Event and platform content management</li>
        <li>Service activity and log monitoring</li>
        <li>Central administration dashboard</li>
      </ul>
    </td>
  </tr>
</table>

## 🧱 Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 15, React 19, Tailwind CSS |
| **Backend** | Express, TypeScript, Node.js |
| **Monorepo** | Nx |
| **Database** | MongoDB with Prisma |
| **Cache** | Redis |
| **Messaging** | Apache Kafka |
| **Real-time** | WebSockets |
| **Payments** | Stripe |
| **Media** | ImageKit |
| **Email** | Nodemailer / SMTP |
| **Documentation** | Swagger |
| **Testing** | Jest |

## 📂 Repository Structure

```text
apps/
  user-ui/              Customer storefront
  seller-ui/            Seller dashboard
  admin-ui/             Administrator dashboard
  api-gateway/          Gateway for the backend services
  auth-service/         Authentication and users
  product-service/      Products and catalog
  seller-service/       Sellers and shops
  order-service/        Orders and payments
  admin-service/        Administration
  chatting-service/     WebSocket chat
  recommendation-service/
                        Personalized recommendations
  kafka-service/        Kafka event consumer
  logger-service/       Kafka log consumer and WebSocket logs

packages/
  components/           Shared UI components
  libs/                 Shared database, Redis, and ImageKit utilities
  middleware/           Authentication and authorization middleware
  utils/                Shared utilities

prisma/
  schema.prisma         MongoDB Prisma schema
```

## 📋 Prerequisites

<table width="100%">
  <tr>
    <th align="left" width="50%">Required tools</th>
    <th align="left" width="50%">Accounts and credentials</th>
  </tr>
  <tr>
    <td valign="top">
      <ul>
        <li>Node.js 18 or newer</li>
        <li>npm 9 or newer</li>
        <li>MongoDB</li>
        <li>Redis</li>
        <li>Apache Kafka on <code>localhost:9092</code></li>
      </ul>
    </td>
    <td valign="top">
      <p>For complete checkout and image-upload flows, you will also need accounts and credentials for:</p>
      <ul>
        <li>Stripe</li>
        <li>ImageKit</li>
        <li>an SMTP email provider</li>
      </ul>
    </td>
  </tr>
</table>

## 🚀 Installation

Clone the repository and install dependencies from the repository root:

```powershell
git clone [https://github.com/Biruk-Bogale/zshop.git](https://github.com/Biruk-Bogale/zshop.git)
cd zshop
npm install
```

## 🏗️ Infrastructure Setup

### MongoDB

Set `DATABASE_URL` to a MongoDB connection string in the root `.env` file. MongoDB must support Prisma and the models in `prisma/schema.prisma`.

Generate the Prisma client before starting the services:

```powershell
npx prisma generate
```

### Redis

Start a local Redis server and configure this value in the root `.env` file:

```dotenv
REDIS_DATABASE_URI="redis://127.0.0.1:6379"
```

An existing Redis server can be used instead.

### Kafka

The Kafka configuration currently expects a broker at `localhost:9092`. Start Kafka locally before running the Kafka-dependent services.

The application uses topics such as:

- `users-events`
- logger-related Kafka events

## 🔐 Environment Variables

> [!WARNING]
> The repository contains `.env` files for local development. Replace any sample, committed, or placeholder values with credentials owned by you. **Do not commit real secrets.**
>
> If credentials were previously committed, rotate every affected password and API key before publishing or deploying the project.

<details>
<summary><strong>Root <code>.env</code></strong></summary>

```dotenv
DATABASE_URL="mongodb://localhost:27017/zshop"
REDIS_DATABASE_URI="redis://127.0.0.1:6379"

ACCESS_TOKEN_SECRET="replace-with-a-long-random-secret"
REFRESH_TOKEN_SECRET="replace-with-a-different-long-random-secret"

SMTP_HOST="smtp.example.com"
SMTP_PORT="587"
SMTP_SERVICE="example"
SMTP_USER="your-email@example.com"
SMTP_PASS="your-smtp-password"

STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."

IMAGEKIT_PUBLIC_KEY="your-imagekit-public-key"
IMAGEKIT_SECRET_KEY="your-imagekit-private-key"
```

</details>

<details>
<summary><strong>Customer UI: <code>apps/user-ui/.env</code></strong></summary>

```dotenv
NEXT_PUBLIC_SERVER_URI="http://localhost:8080"
NEXT_PUBLIC_SELLER_SERVER_URI="http://localhost:3001"
NEXT_PUBLIC_CHATTING_WEBSOCKET_URI="ws://localhost:6006"
NEXT_PUBLIC_STRIPE_PUBLIC_KEY="pk_test_..."
```

</details>

<details>
<summary><strong>Seller UI: <code>apps/seller-ui/.env</code></strong></summary>

```dotenv
NEXT_PUBLIC_SERVER_URI="http://localhost:8080"
NEXT_PUBLIC_USER_UI_LINK="http://localhost:3000"
NEXT_PUBLIC_CHATTING_WEBSOCKET_URI="ws://localhost:6006"
```

</details>

<details>
<summary><strong>Admin UI: <code>apps/admin-ui/.env</code></strong></summary>

```dotenv
NEXT_PUBLIC_SERVER_URI="http://localhost:8080"
NEXT_PUBLIC_USER_UI_LINK="http://localhost:3000"
NEXT_PUBLIC_SOCKET_URI="ws://localhost:6008"
```

</details>

## ⚡ Running the Application

### Start the backend services

From the repository root:

```powershell
npx nx run-many --target=serve --projects=api-gateway,auth-service,product-service,seller-service,order-service,admin-service,chatting-service,recommendation-service,kafka-service,logger-service
```

This runs the API gateway and all backend services in parallel.

Alternatively, run an individual service:

```powershell
npx nx serve auth-service
npx nx serve product-service
npx nx serve api-gateway
```

The root `npm run dev` script can also start all Nx projects that expose a `serve` target:

```powershell
npm run dev
```

### Start the web applications

Open separate terminals in the repository root:

<table width="100%">
  <tr>
    <th align="left" width="50%">npm scripts</th>
    <th align="left" width="50%">Nx commands</th>
  </tr>
  <tr>
    <td valign="top"><pre><code>npm run user-ui
npm run seller-ui
npm run admin-ui</code></pre></td>
    <td valign="top"><pre><code>npx nx dev user-ui
npx nx dev seller-ui
npx nx dev admin-ui</code></pre></td>
  </tr>
</table>

## 🌐 Local URLs

| Application or service | Local URL |
| :--- | :--- |
| Customer storefront | http://localhost:3000 |
| Seller portal | http://localhost:3001 |
| Admin portal | http://localhost:3002 |
| API gateway | http://localhost:8080 |
| Auth service | http://localhost:6001 |
| Product service | http://localhost:6002 |
| Seller service | http://localhost:6003 |
| Order service | http://localhost:6004 |
| Admin service | http://localhost:6005 |
| Chatting service | http://localhost:6006 |
| Recommendation service | http://localhost:6007 |
| Logger service | http://localhost:6008 |

> [!NOTE]
> The API gateway is the browser-facing entry point. It proxies requests to the services on ports `6001`–`6007`.

Swagger documentation is available for services that expose it, beginning with:

- http://localhost:6001/docs-json
- http://localhost:6002/docs-json

## 💳 Stripe Webhooks

To test Stripe webhooks locally, install and configure the Stripe CLI, then forward events to the order service:

```powershell
stripe listen --forward-to localhost:6004/api/create-order
```

Set the printed webhook signing secret as `STRIPE_WEBHOOK_SECRET` in the root `.env`.

## 🛠️ Useful Commands

```powershell
# Show all Nx projects
npx nx show projects

# Show targets for a project
npx nx show project auth-service

# Visualize the workspace
npx nx graph

# Build a project
npx nx build auth-service
npx nx build user-ui

# Run tests
npx nx test auth-service

# Generate Swagger output for a service
npm run auth-docs
npm run product-docs
```

## 📝 Development Notes

- The API gateway allows local requests from ports `3000`, `3001`, and `3002`.
- The Kafka integration in `packages/utils/kafka/index.ts` currently uses a local broker at `localhost:9092`.
- Some features require third-party credentials and cannot be fully exercised with placeholder values.
- Prisma is configured for MongoDB, so use a MongoDB connection string rather than a PostgreSQL or MySQL URL.
- Restart Nx and Next.js processes after changing environment variables.

## 🤝 Contributing

1. Create a branch from the active development branch.
2. Keep changes focused and follow the existing TypeScript, Nx, and folder conventions.
3. Add or update Jest tests for behavior changes.
4. Run formatting and the relevant build/test targets before opening a pull request.
5. Never commit API keys, database passwords, webhook secrets, or private tokens.
