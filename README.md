<!-- FinTrack Hub README -->

<div align="center">

# FinTrack Hub

### Your finances, organized. Your teams, in sync.

A full-stack personal finance and collaborative expense management platform designed to make tracking, planning, and sharing expenses simple.

<p>
  <a href="https://github.com/digvijay1129/fintrack-hub">
    <img src="https://img.shields.io/badge/GitHub-FinTrack%20Hub-181717?style=for-the-badge&logo=github" alt="GitHub repository" />
  </a>
  <img src="https://img.shields.io/badge/Status-In%20Development-F59E0B?style=for-the-badge" alt="In development" />
  <img src="https://img.shields.io/badge/Node.js-20.19%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 20.19 or later" />
</p>

<p>
  <img src="https://img.shields.io/badge/Frontend-React%2019-61DAFB?style=flat-square&logo=react&logoColor=20232A" alt="React 19" />
  <img src="https://img.shields.io/badge/Build-Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Backend-Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

[Explore the Repository](https://github.com/digvijay1129/fintrack-hub) · [Report an Issue](https://github.com/digvijay1129/fintrack-hub/issues)

</div>

---

## About the Project

**FinTrack Hub** is a finance management SaaS application focused on two connected use cases:

- **Personal finance:** record income and expenses, manage budgets, review spending patterns, and organize financial information.
- **Team expense collaboration:** create teams, record shared expenses, split costs, track balances, and manage settlements.

The product is being built with a strong focus on a modern and user-friendly interface, dependable financial calculations, secure access control, and maintainable full-stack architecture.

> **Development transparency:** FinTrack Hub is currently in development. The repository contains the initial application foundation and developer setup. The finance workflows listed below are planned capabilities; they should not be interpreted as already completed features. This README will be updated as functionality is implemented and verified.

## Product Highlights

| Area | Planned capabilities |
|---|---|
| Personal finance | Income and expense tracking, categories, search, filters, and transaction history |
| Budgeting | Monthly and category budgets, utilization, remaining balance, and budget alerts |
| Dashboard | Income, expenses, balance, spending trends, category breakdowns, and recent activity |
| Reports | Date-range reports, financial comparisons, PDF, CSV, and Excel exports |
| Receipts | Secure receipt attachments and OCR-assisted data extraction |
| Recurring transactions | Recurrence schedules, upcoming reminders, and duplicate prevention |
| Team collaboration | Teams, invitations, members, shared expenses, and activity |
| Expense splitting | Equal, percentage-based, and custom splits |
| Settlements | Member balances, settlement suggestions, and payment history |
| Financial planning | Savings goals, financial calendar, and data-driven insights |
| Administration | Separate Admin dashboard, account management, and audit records |

## Application Roles

FinTrack Hub will have **exactly two application-wide roles**.

| Role | Responsibilities |
|---|---|
| **User** | Manage personal income, expenses, budgets, reports, savings goals, and team activities they are authorized to access. |
| **Admin** | Access a separate administrative dashboard and perform authorized user and platform management tasks. |

**Access-control principles**

- Every public registration receives the **User** role by default.
- A user cannot assign or promote themselves to Admin.
- Role checks and resource ownership are enforced by the backend.
- Team ownership and team membership are team-level permissions, not additional application-wide roles.
- Private financial data is only accessible to its owner or explicitly authorized team members.
- Administrative access to private financial records must be restricted, justified, and audited.

## User Experience and Design Goals

The interface is being designed as a modern finance SaaS product rather than a generic admin template.

- Clean layouts, clear information hierarchy, and consistent spacing.
- Restrained emerald or teal brand accents with neutral surfaces.
- Readable financial cards, charts, tables, and transaction forms.
- Responsive desktop sidebar and mobile navigation.
- Light and dark themes.
- Accessible controls, keyboard focus states, and readable contrast.
- Clear validation, loading, error, and empty states.
- Subtle, purposeful interactions and useful feedback.

The priority is to make financial information understandable and everyday actions easy to complete.

## Technology Stack

### Current foundation

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 7 |
| Styling | Tailwind CSS 3 |
| Routing | React Router 7 |
| API client | Axios |
| Charts | Recharts |
| Icons | React Icons |
| Backend | Node.js, Express 5 |
| Database / ODM | MongoDB, Mongoose |
| Validation | Zod |
| Security middleware | Helmet, CORS, express-rate-limit |
| Logging | Pino HTTP |
| Authentication dependencies | bcryptjs, JSON Web Token |

### Planned integrations

These providers will be configured when their corresponding features are implemented:

- **Cloudinary** — receipt and document storage.
- **OCR service** — extraction of receipt information for user review.
- **Exchange-rate API** — currency conversion.
- **Email provider** — verification, password reset, and optional notifications.

## Architecture

FinTrack Hub uses a client-server architecture. The frontend communicates with the Express API through REST endpoints; the backend owns validation, authorization, business rules, and persistence.

\`\`\`text
┌──────────────────────────────────────────────┐
│                React Frontend                │
│       Vite · React Router · Tailwind          │
│       Pages · Components · API Client        │
└──────────────────────┬───────────────────────┘
                       │ HTTP / REST
                       │ /api
                       ▼
┌──────────────────────────────────────────────┐
│              Express API Server              │
│       Middleware · Routes · Validation       │
│       Controllers · Business Services       │
└──────────────────────┬───────────────────────┘
                       │ Mongoose
                       ▼
┌──────────────────────────────────────────────┐
│                   MongoDB                    │
│     Users · Transactions · Budgets · Teams   │
│      Shared Expenses · Settlements           │
└──────────────────────────────────────────────┘

          Planned external integrations
          ├── Cloudinary (receipt storage)
          ├── OCR provider
          ├── Exchange-rate provider
          └── Email provider
\`\`\`

### Repository structure

\`\`\`text
fintrack-hub/
├── client/                 # React + Vite application
│   └── src/
│       ├── api/
│       ├── components/
│       ├── features/
│       ├── layouts/
│       ├── pages/
│       ├── hooks/
│       ├── context/
│       └── styles/
├── server/                 # Express REST API
│   └── src/
│       ├── config/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       ├── validators/
│       └── utils/
├── docs/                   # Architecture and development docs
├── .github/workflows/      # Continuous integration
├── package.json            # npm workspace scripts
└── README.md
\`\`\`

The structure may evolve as domain modules are introduced.

## Current Implementation Status

### Foundation present in the repository

- [x] Frontend and backend workspace structure.
- [x] React + Vite application shell.
- [x] React Router foundation.
- [x] Centralized Axios API client.
- [x] Express REST API foundation.
- [x] Environment configuration and validation.
- [x] MongoDB connection setup with Mongoose.
- [x] Security and request middleware baseline.
- [x] API liveness and database readiness endpoints.
- [x] Centralized API error handling and response conventions.
- [x] Architecture, API, and local development documentation.
- [x] GitHub Actions CI configuration.

### Not implemented yet

The following are planned development work, not completed product features:

- [ ] Registration, login, and production-ready authorization.
- [ ] User and Admin dashboards and account workflows.
- [ ] Personal income, expenses, and budgets.
- [ ] Financial analytics and reports backed by user records.
- [ ] Receipt uploads and OCR.
- [ ] Recurring transactions and multi-currency support.
- [ ] Notifications and reminders.
- [ ] Teams, shared expenses, and settlements.
- [ ] Approval workflows and advanced financial insights.
- [ ] Savings goals and financial calendar.
- [ ] Production deployment of the complete application.

## Development Roadmap

The project will be delivered incrementally in the following phases:

| Phase | Development scope |
|---:|---|
| 1 | Project Foundation and GitHub Setup |
| 2 | Modern UI Design System and User Experience |
| 3 | Authentication and User/Admin Roles |
| 4 | User Onboarding and Personal Finance Profile |
| 5 | Personal Income and Expense Management |
| 6 | Budget Management |
| 7 | User Financial Dashboard |
| 8 | Search, Analytics, Reports, and Exports |
| 9 | Receipt and Document Management |
| 10 | Multi-Currency and Recurring Transactions |
| 11 | Notifications and Reminders |
| 12 | Team Management and Collaboration |
| 13 | Shared Expenses and Expense Splitting |
| 14 | Settlements and Payment History |
| 15 | Financial Approvals and Administration |
| 16 | Advanced Financial Insights |
| 17 | Responsive Design and Accessibility |
| 18 | Performance and Database Optimization |
| 19 | Savings Goals and Financial Calendar |
| 20 | OCR Receipt Scanner |
| 21 | Deployment and Production Configuration |
| 22 | Testing, Security, and Reliability |
| 23 | Portfolio and Technical Documentation |

Each phase will be implemented, tested, and reviewed before dependent functionality is marked complete.

## Getting Started

### Prerequisites

- Node.js 20.19 or later (Node.js 22 LTS recommended).
- npm 10 or later.
- Git.
- MongoDB Community Server or a MongoDB Atlas database.

Check installed versions:

\`\`\`bash
node --version
npm --version
git --version
\`\`\`

### 1. Clone the repository

\`\`\`bash
git clone https://github.com/digvijay1129/fintrack-hub.git
cd fintrack-hub
\`\`\`

### 2. Configure environment files

macOS / Linux:

\`\`\`bash
cp server/.env.example server/.env
cp client/.env.example client/.env
\`\`\`

Windows PowerShell:

\`\`\`powershell
Copy-Item server/.env.example server/.env
Copy-Item client/.env.example client/.env
\`\`\`

Configure the values in **server/.env**:

| Variable | Purpose |
|---|---|
| NODE_ENV | Runtime environment |
| PORT | Express server port (default: 5000) |
| CLIENT_ORIGIN | Allowed frontend origin (default: http://localhost:5173) |
| MONGODB_URI | MongoDB connection string |
| JWT_ACCESS_SECRET | Private token-signing secret; use a unique random value of at least 32 characters |
| JWT_ACCESS_EXPIRES_IN | Access-token lifetime |
| LOG_LEVEL | Server logging level |

The client environment uses:

\`\`\`env
VITE_API_BASE_URL=/api
\`\`\`

Never put database credentials or private signing secrets in client-side environment variables. Do not commit local .env files.

### 3. Install dependencies

Run from the repository root:

\`\`\`bash
npm install
\`\`\`

### 4. Start the application

\`\`\`bash
npm run dev
\`\`\`

Default local addresses:

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5000 |
| API liveness | http://localhost:5000/api/health |
| API readiness | http://localhost:5000/api/health/ready |

The Vite development proxy forwards frontend \`/api\` requests to the Express server. Readiness reports HTTP 503 until MongoDB is connected.

### 5. Run quality checks

Run from the repository root:

\`\`\`bash
npm test
npm run lint
npm run build
\`\`\`

See [docs/development.md](docs/development.md) for environment details and troubleshooting.

## API Conventions

Application endpoints are mounted under **/api**.

Successful response format:

\`\`\`json
{
  "success": true,
  "data": {}
}
\`\`\`

Error response format:

\`\`\`json
{
  "success": false,
  "error": {
    "code": "ROUTE_NOT_FOUND",
    "message": "Readable error message"
  }
}
\`\`\`

Current foundation endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | / | API identity and endpoint information |
| GET | /api/health | Liveness and database connection state |
| GET | /api/health/ready | Readiness check |

See [docs/api.md](docs/api.md) for response conventions and future endpoint requirements.

## Security and Financial Data Principles

- Hash passwords; never store plaintext passwords.
- Validate request bodies, query parameters, and identifiers on the server.
- Enforce authentication, role checks, and resource ownership on protected APIs.
- Prevent User-to-Admin privilege escalation.
- Keep private credentials in server environment variables or deployment secret stores.
- Validate upload types and sizes; protect private receipt access.
- Use consistent monetary precision and explicit currency handling.
- Prevent duplicate financial submissions.
- Preserve completed settlement and payment history.
- Audit sensitive administrative and financial changes.
- Never expose another user's private financial information.

## Testing and Quality Strategy

The planned test coverage includes:

- Unit tests for financial calculations and utility functions.
- API tests for authentication and authorization.
- Frontend component and interaction tests.
- Integration tests for transactions, budgets, teams, and settlements.
- User/Admin permission and resource-ownership tests.
- Report and export validation.
- Receipt upload and OCR confirmation tests.
- Responsive and accessibility checks.
- Production build and deployment verification.

A feature should only be marked complete after its implementation and relevant checks have been verified.

## Deployment Plan

The intended deployment options are:

| Component | Planned platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| Receipt storage | Cloudinary |

Production CORS, secrets, database access, file permissions, health checks, and route behavior must be verified before release.

## Documentation

- [Architecture](docs/architecture.md)
- [Local Development Guide](docs/development.md)
- [API Conventions](docs/api.md)

## Author

**Digvijay** · [GitHub Profile](https://github.com/digvijay1129)

**Repository:** [github.com/digvijay1129/fintrack-hub](https://github.com/digvijay1129/fintrack-hub)

---

<div align="center">

**FinTrack Hub**

*Clearer finances. Smarter planning. Easier collaboration.*

</div>
