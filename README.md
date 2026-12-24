# Balance Management System (OneStop Batch 17)

Fullstack multi-tenant accounting and balance management application from OneStop Batch 17. Consists of a Spring Boot 4 REST API (`balance-api`), a Next.js 16 frontend (`balance-web`), and Docker Compose infrastructure for PostgreSQL 18 and Mailpit.

## Architecture

```mermaid
flowchart LR
    Web["balance-web (Next.js 16 / React 19)"] -->|JWT Bearer| API["balance-api (Spring Boot 4 / Java 25)"]
    API --- DB[("PostgreSQL 18 (5432)")]
    API -->|SMTP 1025| Mail["Mailpit (Web UI 8025)"]
```

## Components

- `balance-api` — Spring Boot 4.1.1 backend with Spring Security, JJWT access/refresh tokens, OTP/email account activation, role-based access (`anonymous`, `member`, `partner`, `management`), ledger entries, balance reporting, company registration, and subscription plan management.
- `balance-web` — Next.js 16.3, React 19, TypeScript, Tailwind CSS v4, shadcn/ui, React Hook Form, and Zod v4 client application.
- `docker-compose.yml` — PostgreSQL 18 (`postgres:18-alpine`) and Mailpit (`axllent/mailpit`) for local email testing.
- `Functional Requirements.mdj` — StarUML model for functional requirements.

## API Route Groups (`balance-api`)

| Role / Group | Base Paths |
| :--- | :--- |
| Public / Auth | `/anonymous/auth`, `/anonymous/signup`, `/anonymous/activate` |
| Member | `/member/balance`, `/member/company`, `/member/ledger`, `/member/entry` |
| Partner | `/partner/registration`, `/partner/subscription`, `/partner/employee`, `/partner/state` |
| Management | `/management/users`, `/management/registrations`, `/management/subscriptions`, `/management/master/plans`, `/management/master/payments` |

## Stack

- **Backend:** Java 25, Spring Boot 4.1.1, Spring Security, JJWT 0.13, Spring Data JPA, Spring Mail, PostgreSQL 18, Lombok
- **Frontend:** Next.js 16, React 19, TypeScript 5, Tailwind CSS v4, shadcn/ui, React Hook Form, Zod v4
- **Infrastructure:** Docker Compose (PostgreSQL 18, Mailpit)

## Running Locally

### 1. Start Infrastructure (PostgreSQL & Mailpit)
Create a `.env` file alongside `docker-compose.yml`:
```env
POSTGRES_USER=balancedb
POSTGRES_PASSWORD=balancepwd
POSTGRES_DB=balancedb
```
Start containers:
```bash
docker compose up -d
```
Mailpit web inbox is available at `http://localhost:8025`.

### 2. Run Backend (`balance-api`)
Requires **Java 25**:
```bash
cd balance-api
./mvnw spring-boot:run        # Linux / macOS
.\mvnw.cmd spring-boot:run    # Windows
```

### 3. Run Frontend (`balance-web`)
Requires **Node.js 20+ / 22 LTS**:
```bash
cd balance-web
npm install
npm run dev
```
Open `http://localhost:3000`.
