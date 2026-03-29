# SubscriptionBox

> Subscription box service with recurring orders and curation

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Angular, TypeScript, NestJS, Stripe, PostgreSQL

## 🏗️ Architecture
Backend service with Angular, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/subscriptionbox
cd subscriptionbox

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
