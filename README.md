# AI-Based Job Tracker

AI-Based Job Tracker is a full-stack web application for organizing a job search and comparing a resume with a specific job description. Users can create an account, record and update job applications, upload a PDF resume, and review AI-generated resume analysis and previous results.

## Features

- Account registration and sign-in, with session cookies
- Create, view, and update job application records
- Upload a PDF resume with a company, role, and job description
- Extract resume text and request an AI-powered match analysis
- View analysis results and analysis history
- Responsive React interface

## Technology

| Area | Tools |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, React Router, TanStack Query, Tailwind CSS |
| Backend | Node.js, Express 5, Mongoose, JWT, bcrypt |
| Data and services | MongoDB, Redis, OpenAI API |

The repository contains two independently installed applications: `frontend/` and `backend/`.

## Requirements

- Node.js 20.19+ (or 22.12+) and npm
- A MongoDB database
- A Redis instance
- An OpenAI API key

You will also need credentials for the services you configure. Do not commit `.env` files, API keys, or production secrets.

## Installation

Clone the repository and install dependencies for each application:

```bash
git clone https://github.com/Dushant-A-Banpurkar/AI-Based-Job-Tracker.git
cd AI-Based-Job-Tracker

cd backend
npm install
cd ../frontend
npm install
cd ..
```

### Configure the backend

Create `backend/.env` with the following values. Use a backend port other than the frontend's Vite port; the example uses `5000`.

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/ai-job-tracker
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRE=7d
REDIS_URL=redis://127.0.0.1:6379
OPENAI_API_KEY=replace-with-your-openai-api-key
NODE_ENV=development
ALLOWED_ORIGINS=http://localhost:4000,https://your-frontend-domain.vercel.app
```

`MONGODB_URI`, `JWT_SECRET`, `REDIS_URL`, and `OPENAI_API_KEY` are required by the backend at startup. `PORT` defaults to `4000`, `JWT_EXPIRE` defaults to `7d`, and `NODE_ENV` defaults to `development`. `ALLOWED_ORIGINS` is optional and accepts a comma-separated list of trusted frontend origins for CORS; include your deployed frontend domains when hosting the app externally.

If you configure the optional S3 integration, also provide `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `AWS_REGION`, and `AWS_S3_BUCKET`. These are not required for the current in-memory PDF extraction flow.

### Configure the frontend

Create `frontend/.env`:

```env
VITE_BACKEND_API=http://localhost:5000
```

Set this to the backend origin, without an `/api` suffix. Vite serves the frontend at `http://localhost:4000` by default.

## Usage

Start each application in a separate terminal from the repository root.

**Backend**

```bash
cd backend
npm run dev
```

The API starts at `http://localhost:5000` with the configuration above.

**Frontend**

```bash
cd frontend
npm run dev
```

Open `http://localhost:4000`, register or sign in, and then:

1. Add a job application with the available application form.
2. View your applications and update a record when its details or status change.
3. Open the resume analyzer, upload a PDF, and enter the company, role, and job description.
4. Submit the analysis and review the result. Use the history view to revisit previous analyses.

Resume text and job-description data are stored by the application and sent to OpenAI for analysis. Only use documents and data you are comfortable processing through those services.

### Production build

Build and preview the frontend with:

```bash
cd frontend
npm run build
npm run preview
```

Run the backend with `npm start` from `backend/`. Configure production environment variables and database/service access in your hosting environment; do not place production secrets in frontend variables or source control. The backend currently permits requests from specific configured frontend origins, so update its CORS allowlist in `backend/src/main.js` when deploying to a different frontend domain.

## API overview

All API routes are mounted beneath the configured backend origin.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/signup` | Register an account |
| `POST` | `/api/auth/signin` | Sign in |
| `GET` | `/api/auth/me` | Get the current signed-in user |
| `POST` | `/api/auth/logout` | Sign out |
| `POST` | `/api/application/add` | Add an application |
| `POST` | `/api/application/get` | List applications |
| `GET` | `/api/application/id/:id` | Get an application by ID |
| `PUT` | `/api/application/update` | Update an application |
| `POST` | `/api/pdf/upload-single` | Upload a PDF resume and associated job details |
| `POST` | `/api/analysis/analyzing/:userId` | Generate an analysis |
| `GET` | `/api/analysis/getanalysis/:id` | Get an analysis by ID |
| `POST` | `/api/analysis/analysis-history` | Get analysis history |
| `GET` | `/` | Liveness check (`Server is awake`) |
| `GET` | `/ready` | Readiness check (MongoDB connection status) |

## System Design & Architecture

### 1. High-Level Architecture

The application follows a decoupled client-server architecture with **frontend-driven backend failover**, **in-memory PDF text extraction**, **dual-LLM fallback** for resume evaluation, and **MongoDB + Redis** persistence.

![AI-Based Job Tracker High-Level System Architecture](docs/images/system-architecture.jpg)

<details>
<summary>View Mermaid source</summary>

```mermaid
flowchart TB
    User["User Browser"]

    subgraph FE["Frontend (Vercel - React 19 + TypeScript + Vite)"]
        Router["React Router v7 (Public + Protected Routes)"]
        Query["TanStack Query v5 (Server-State Cache)"]
        ApiClient["backendApi.ts (Failover + /ready Probe Cache)"]
    end

    subgraph BE["Backend API (Render / Docker - Node.js 20 + Express 5)"]
        Primary["Primary API Server"]
        Backup["Backup API Server (Optional)"]
        MW["Middleware (CORS Allowlist, JSON, cookie-parser)"]
        AuthRoute["/api/auth"]
        AppRoute["/api/application"]
        PdfRoute["/api/pdf (Multer Memory 10MB + pdfjs-dist)"]
        AnalysisRoute["/api/analysis"]
        KeepAlive["Keep-Alive Scheduler (14 min ping)"]
    end

    subgraph Data["Data & Cache Layer"]
        Mongo["MongoDB (Mongoose Pool: min 1, max 10)"]
        Redis["Redis (ioredis - session:{userId})"]
    end

    subgraph External["External Services"]
        OpenAI["OpenAI API (gpt-4o-mini - Primary)"]
        Gemini["Gemini API (gemini-2.5-flash-lite - Fallback)"]
        S3["AWS S3 (Optional / Inactive)"]
    end

    User --> Router
    Router --> Query
    Query --> ApiClient
    ApiClient -->|"Primary (checked via /ready)"| Primary
    ApiClient -.->|"Failover on unhealthy or GET 502/503/504"| Backup
    Primary --> MW
    Backup --> MW
    MW --> AuthRoute
    MW --> AppRoute
    MW --> PdfRoute
    MW --> AnalysisRoute
    KeepAlive -.->|"GET main & backup URLs"| Primary
    KeepAlive -.-> Backup

    AuthRoute --> Mongo
    AuthRoute --> Redis
    AppRoute --> Mongo
    PdfRoute --> Mongo
    PdfRoute -.->|"Legacy/optional path"| S3
    AnalysisRoute --> Mongo
    AnalysisRoute -->|"1. Primary JSON analysis"| OpenAI
    AnalysisRoute -.->|"2. Fallback on error"| Gemini
```

</details>

### 2. Core Component Responsibilities

| Layer | Component / File | Responsibility |
| --- | --- | --- |
| Presentation | `frontend/src/App.tsx`, `frontend/src/pages/` | SPA routing, dashboards, application forms, resume analyzer, analysis view, and history |
| Route Guard | `frontend/src/layouts/DashboardLayout.tsx` | Checks `useAuthUser()` and redirects unauthenticated users to `/login` |
| State & API Hooks | `frontend/src/hooks/` | TanStack Query queries/mutations for auth, CRUD applications, PDF upload, analysis, and history |
| Failover Client | `frontend/src/lib/backendApi.ts` | Probes `/ready` (3s timeout; caches `10s` healthy / `2s` unhealthy) and fails over across `VITE_BACKEND_API` and `VITE_BACKEND_BACKUP_API` |
| API Entrypoint | `backend/src/main.js` | Express 5 bootstrap, CORS allowlist, body/cookie parsing, `/ready` health check, route mounting, and 14-min keep-alive pings |
| Auth & Validation | `backend/src/controllers/auth.js`, `utils/generateToken.js`, `middlewares/protectRoutes.js`, `validators/userValidator.js` | Zod signup validation, bcrypt hashing, JWT signing, HTTP-only cookie emission, and Redis session writes |
| Application Tracker | `backend/src/controllers/application.js` | Create, list (sorted by `applied_date` desc), get by ID, and ownership-checked update of job applications |
| PDF Ingestion | `backend/src/controllers/pdfEx.js`, `middlewares/uploadMemory.js`, `helper/pdfDataExtractor.js` | Accepts PDF into memory (`10 MB` limit), extracts page-by-page text with `pdfjs-dist`, upserts resume record per `userId` |
| AI Analysis Engine | `backend/src/controllers/analysis.js`, `config/openai.js` | Builds strict recruiter/ATS prompt, calls `gpt-4o-mini` with JSON output, falls back to `gemini-2.5-flash-lite`, normalizes `shortlistChance`, upserts analysis |
| Persistence | `backend/src/config/database.js`, `config/redis.js`, `models/` | Mongoose connection pool (`maxPoolSize: 10`, `minPoolSize: 1`, IPv4) and `ioredis` client |

### 3. Request & Data Flows

#### A. Authentication & Session Flow

```mermaid
sequenceDiagram
    actor U as User
    participant FE as React SPA
    participant BE as Express API
    participant DB as MongoDB
    participant R as Redis

    U->>FE: Submit signup / signin form
    FE->>BE: POST /api/auth/signup or /signin (credentials: include)
    BE->>DB: Validate & create or query user
    BE->>BE: Sign JWT (HS256, JWT_EXPIRE)
    BE->>R: SET session:{userId} token EX ttl
    BE-->>FE: 200 OK + Set-Cookie jwt (HttpOnly, Secure, SameSite=None)
    FE->>FE: Cache user in TanStack Query & user_session cookie

    U->>FE: Open protected route (DashboardLayout)
    FE->>BE: GET /api/auth/me (cookie: jwt)
    BE->>BE: protectRoutes verifies JWT
    BE->>DB: Load user excluding password
    BE-->>FE: 200 OK (user profile)
```

#### B. Resume Upload & Dual-LLM Analysis Flow

![Resume Upload & Dual-LLM Analysis Pipeline](docs/images/resume-analysis-pipeline.jpg)

<details>
<summary>View Mermaid source</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant FE as React SPA
    participant BE as Express API
    participant PDF as pdfjs-dist
    participant DB as MongoDB
    participant OAI as OpenAI (gpt-4o-mini)
    participant GEM as Gemini (2.5-flash-lite)

    U->>FE: Upload PDF + company + role + job description
    FE->>BE: POST /api/pdf/upload-single (multipart/form-data)
    BE->>BE: Multer stores file in memory (max 10 MB)
    BE->>PDF: extractTextFromArrayBuffer(buffer)
    PDF-->>BE: Extracted page text
    BE->>DB: Upsert Resume Data by userId
    BE-->>FE: 200 OK
    FE->>FE: Navigate to /analysis

    FE->>BE: POST /api/analysis/analyzing/:userId
    BE->>DB: Fetch Resume Data by userId
    BE->>OAI: chat.completions.create (json_object, temp 0.2)
    alt OpenAI succeeds
        OAI-->>BE: Structured JSON evaluation
    else OpenAI fails
        BE->>GEM: Fallback chat.completions.create (json_object)
        GEM-->>BE: Structured JSON evaluation
    end
    BE->>BE: Sanitize shortlistChance & record responseTimeMs
    BE->>DB: Upsert Analysis by userId + companyName + role
    BE-->>FE: 200 OK (saved Analysis document)
```

</details>

### 4. Data Model (ER Diagram)

![MongoDB Data Model ER Diagram](docs/images/data-model-erd.jpg)

<details>
<summary>View Mermaid source</summary>

```mermaid
erDiagram
    USERS ||--o{ APPLICATION_DATA : tracks
    USERS ||--o{ RESUME_DATA : uploads
    USERS ||--o{ ANALYSIS : receives

    USERS {
        ObjectId _id PK
        string firstname
        string lastname
        string email UK
        string username UK
        string password
        date createdAt
        date updatedAt
    }

    APPLICATION_DATA {
        ObjectId _id PK
        ObjectId userId FK
        string company
        string role
        string status
        date applied_date
        string location
        string interview_date
        string notes
        date createdAt
        date updatedAt
    }

    RESUME_DATA {
        ObjectId _id PK
        ObjectId userId FK
        string companyName
        string role
        string jobDescription
        string pdfTextData
        date createdAt
        date updatedAt
    }

    ANALYSIS {
        ObjectId _id PK
        ObjectId userId FK
        string companyName
        string role
        number overallScore
        number atsScore
        number impactScore
        number credibilityScore
        string shortlistChance
        array strengths
        array weaknesses
        array matchedSkills
        array missingSkills
        array importantKeywordsFound
        array missingKeywords
        array redFlags
        string recruiterSummary
        object scoreBreakdown
        array suggestions
        string aiProvider
        string modelUsed
        number responseTimeMs
        date createdAt
        date updatedAt
    }
```

</details>

- `scoreBreakdown` (embedded, no `_id`): `technicalSkills`, `projectRelevance`, `experienceRelevance`, `achievements`, `formatAndATS` (each `0–100`).
- `suggestions[]` (embedded, no `_id`): `category`, `problem`, `before`, `after`, `reason`.
- `Resume Data` is currently upserted per `userId` (latest uploaded resume/JD pair overwrites the previous one).
- `Analysis` is indexed on `userId` and upserted by `{ userId, companyName, role }`.

### 5. Frontend Routing & State Architecture

| Scope | Routes | Notes |
| --- | --- | --- |
| Public | `/`, `/login`, `/register` | Landing page and auth forms |
| Protected (`DashboardLayout`) | `/dashboard`, `/analyzer`, `/analysis`, `/analysis/:id`, `/history`, `/jobapplication`, `/addapplication`, `/updateapplication/:id`, `/settings` | Guarded by `useAuthUser()` query; renders responsive sidebar/mobile drawer |

- **Caching:** TanStack Query keys (`["authUser"]`, `["applications", userId]`, `["analysis-result", userId]`, `["history", userId]`) use a `5 min` `staleTime`.
- **SPA Hosting:** `frontend/vercel.json` rewrites all paths to `/` for client-side routing.

### 6. Deployment, Reliability & Scaling

- **Primary + Backup Failover:** Setting `VITE_BACKEND_BACKUP_API` enables automatic client failover in `fetchInterviewBackend`. Non-`GET` requests are not retried automatically after a network error to avoid duplicate writes.
- **Health Probes:** `GET /ready` verifies `mongoose.connection.readyState === 1` (`200` ready / `503` not ready).
- **Cold-Start Mitigation:** `backend/src/main.js` pings `RENDER_URL` and `BACKUP_RENDER_URL` every 14 minutes.
- **Containerization:** `backend/DockerFile` builds on `node:20-alpine`, exposes port `5000`, and runs `npm start`.
- **Stateless Scaling Note:** Because PDFs are processed in memory via Multer and not persisted to local disk, backend instances can scale horizontally once shared MongoDB and Redis instances are used.

### 7. Security & Hardening Notes

Current design includes CORS origin allowlisting, `HttpOnly`/`Secure`/`SameSite=None` JWT cookies, bcrypt password hashing on signup, Zod schema validation on signup, and a `10 MB` file-size cap on PDF uploads.

Known gaps in the current implementation to address in future iterations:

- **Route protection:** `protectRoutes` is currently applied only to `GET /api/auth/me`; `/api/application`, `/api/pdf`, and `/api/analysis` rely on `userId` passed in request params/body.
- **Redis session enforcement:** Session validation inside `protectRoutes` is commented out, and `logout` reads `req.cookie?.jwt` instead of `req.cookies?.jwt`.
- **Password verification:** `bcrypt.compare` in `signin` (`backend/src/controllers/auth.js`) is currently commented out and the guard uses `&&` instead of `||`.
- **Rate limiting:** `rateLimiter` and `analysisRateLimiter` (5 requests / 15 min) are defined in `backend/src/middlewares/rateLimitter.js` and imported in route files, but not yet attached to endpoints.
- **Schema/enum alignment:** `analysis.js` sets `aiProvider = "OpenAI"` while `analysisModel.js` defines enum `["openai", "gemini"]`; `resumeValidator.js` is not yet wired into the upload route.
- **Optional/experimental modules:** AWS S3 (`services/s3Client.js`), Supabase auth middleware (`middlewares/authMiddleware.js`), LangChain (`AI/ai.js`), TensorFlow QnA (`AI/analysis.js`), and Playwright (`controllers/auto-fill.agent.js`) are present in the repo but not active in the request flow.

## Development commands

Run these from the relevant package directory:

| Directory | Command | Description |
| --- | --- | --- |
| `frontend/` | `npm run dev` | Start the Vite development server |
| `frontend/` | `npm run build` | Type-check and build the frontend |
| `frontend/` | `npm run lint` | Run ESLint |
| `frontend/` | `npm run preview` | Preview the production build |
| `backend/` | `npm run dev` | Start the API with nodemon |
| `backend/` | `npm start` | Start the API with Node.js |

## Contributing

Contributions, bug reports, and suggestions are welcome. Before making a change:

1. Open an issue to discuss substantial features or behavior changes.
2. Fork the repository and create a focused branch from the default branch.
3. Make the change, keeping frontend and backend behavior and documentation in sync.
4. Run the relevant checks: `npm run lint` and `npm run build` in `frontend/`; run the backend with `npm run dev` and verify the affected API behavior.
5. Open a pull request describing the change, the reason for it, and any manual or automated checks performed.

Keep credentials and personal resume data out of commits, logs, screenshots, and pull-request examples. There is currently no backend test script defined in `backend/package.json`.

## Project layout

```text
.
├── backend/
│   └── src/
│       ├── controllers/   # Request handling and application logic
│       ├── models/        # MongoDB models
│       ├── routes/        # Express API routes
│       └── config/        # Environment, database, and service configuration
└── frontend/
    └── src/
        ├── components/    # Reusable UI components
        ├── hooks/         # API and application hooks
        ├── layouts/       # Shared page layouts
        └── pages/         # Application screens
```
