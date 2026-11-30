# GeoEnergy Document Workflow

A full-stack document approval workflow application built for the GeoEnergy Full Stack Developer Challenge.

Engineers upload and track technical documents, while Managers review submissions and approve or reject them. Rejected documents can be corrected and resubmitted.

## Live Application

- **Frontend:** https://geo-energy-document-workflow.vercel.app
- **Backend API:** https://geoenergy-document-workflow-production.up.railway.app

## How It Works

Every document moves through a simple approval lifecycle:

```mermaid
stateDiagram-v2
    [*] --> PendingApproval: Engineer uploads
    PendingApproval --> Approved: Manager approves
    PendingApproval --> Rejected: Manager rejects (comment required)
    Rejected --> PendingApproval: Engineer uploads corrected version
    Approved --> [*]
```

| Role | What they can do |
| --- | --- |
| **Engineer** | Upload documents, view their own documents and statuses, resubmit rejected documents |
| **Manager** | View submissions, approve or reject documents (rejection requires a comment) |

Role-based access is enforced by the backend.

## Features

### Authentication and roles

- JWT-based authentication.
- Two roles: Engineer and Manager.
- Role-based access control enforced by the backend.
- Ready-made demo accounts; no sign-up page is required.

### Document workflow

- Upload PDF and image documents with a title, department and document type.
- Track document statuses: Pending Approval, Approved and Rejected.
- Managers can view submissions and approve or reject documents.
- A rejection requires a comment.
- Engineers can view their own documents and their current statuses.
- Engineers can upload a corrected version and resubmit a rejected document.

### Additional functionality

- Search documents by title.
- Filter documents by status and department.
- Document history showing workflow activity.
- Preview supported PDF and image files in the browser.
- Dashboard summaries and charts for document statistics and workflow status.
- In-app notifications for relevant document and workflow updates.
- English and Arabic interface.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Backend | ASP.NET Core Web API, .NET 9 |
| ORM | Entity Framework Core |
| Database | SQLite |
| Authentication | JWT Bearer Authentication |
| Frontend hosting | Vercel |
| Backend hosting | Railway |

## Demo Accounts

The application creates the following ready-made accounts when the backend is initialized for the first time.

| Username | Role | Department | Password |
| --- | --- | --- | --- |
| `ahmed` | Engineer | Exploration | `Engineer@123` |
| `sara` | Engineer | Production | `Engineer@123` |
| `mona` | Manager | Management | `Manager@123` |

These are demonstration credentials only. Change them before using the application in a real environment.

## Run Locally

### Prerequisites

Install:

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Node.js](https://nodejs.org/) (LTS recommended)
- npm (included with Node.js)

### 1. Clone the repository

```bash
git clone https://github.com/nora-ahmed/GeoEnergy-Document-Workflow.git
cd GeoEnergy-Document-Workflow
```

### 2. Configure and run the backend

Set the required environment variables before starting the API.

**Windows PowerShell:**

```powershell
$env:JWT_SECRET="replace-with-a-random-secret-at-least-32-bytes-long"
$env:FRONTEND_URL="http://localhost:5173"
$env:SEED_AHMED_PASSWORD="Engineer@123"
$env:SEED_SARA_PASSWORD="Engineer@123"
$env:SEED_MONA_PASSWORD="Manager@123"
```

**macOS / Linux (bash):**

```bash
export JWT_SECRET="replace-with-a-random-secret-at-least-32-bytes-long"
export FRONTEND_URL="http://localhost:5173"
export SEED_AHMED_PASSWORD="Engineer@123"
export SEED_SARA_PASSWORD="Engineer@123"
export SEED_MONA_PASSWORD="Manager@123"
```

Run the backend (PowerShell):

```powershell
dotnet restore .\backend\GeoEnergy.Api\GeoEnergy.Api.csproj
dotnet run --project .\backend\GeoEnergy.Api\GeoEnergy.Api.csproj
```

Run the backend (macOS / Linux):

```bash
dotnet restore ./backend/GeoEnergy.Api/GeoEnergy.Api.csproj
dotnet run --project ./backend/GeoEnergy.Api/GeoEnergy.Api.csproj
```

The API will start on the local URL shown in the terminal. If Swagger is enabled in the current environment, open `/swagger` on that URL.

### 3. Configure and run the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_BASE_URL=http://localhost:5062/api
```

Replace `5062` with the actual HTTP port shown when the backend starts.

Start the frontend:

```bash
npm run dev
```

Open the local URL printed by Vite, usually:

```text
http://localhost:5173
```

## Environment Variables

### Backend

| Variable | Purpose |
| --- | --- |
| `JWT_SECRET` | Secret used to sign JWTs. Must contain at least 32 bytes. |
| `FRONTEND_URL` | Frontend origin allowed by the backend CORS policy. |
| `SEED_AHMED_PASSWORD` | Initial password for the Ahmed demo account. |
| `SEED_SARA_PASSWORD` | Initial password for the Sara demo account. |
| `SEED_MONA_PASSWORD` | Initial password for the Mona demo account. |
| `DATA_DIR` | Optional persistent directory for the SQLite database. When set, the database is stored as `GeoEnergy.db` in this directory. |

### Frontend

| Variable | Purpose |
| --- | --- |
| `VITE_API_BASE_URL` | Base URL of the backend API, including the `/api` path. |

Do not commit secrets or production environment values to the repository. Configure production variables through the hosting providers.

## Deployment

- The React frontend is deployed on **Vercel**.
- The ASP.NET Core API is deployed on **Railway**.
- The frontend uses `VITE_API_BASE_URL` to communicate with the backend.
- The backend uses `FRONTEND_URL` to configure CORS.
- A persistent Railway volume should be mounted at `/data`, with `DATA_DIR=/data`, so the SQLite database and files stored under that directory survive service restarts and redeployments.

## Project Structure

```text
GeoEnergy-Document-Workflow/
├── backend/
│   └── GeoEnergy.Api/
│       ├── Controllers/
│       ├── Data/
│       ├── DTOs/
│       ├── Models/
│       ├── Services/
│       └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── contexts/
│   │   └── pages/
│   └── package.json
└── GeoEnergy.sln
```

## What to Improve Next

The current version covers the core approval workflow. The items below are ordered by how much they would strengthen the project, starting with production readiness and ending with larger product ideas.

### 1. Security and hardening

- Require strong, unique seed passwords outside of demo environments, and remove the demo credentials from the documentation once the project is no longer a demo.
- Add login rate limiting and account lockout to protect against brute-force attempts.
- Consider short-lived access tokens with refresh tokens if the current JWT lifetime is long.
- Validate uploads more strictly: check file signatures (not just extensions), enforce size limits, and scan for malware.
- Add security headers and tighten the CORS policy to the exact production origin.

### 2. Data and storage

- Replace SQLite with PostgreSQL for concurrent writes, backups and easier scaling (Railway offers managed Postgres).
- Move uploaded files to object storage such as S3, Azure Blob Storage or Cloudflare R2, so files no longer depend on a single volume.
- Keep every submitted version of a document, so reviewers can compare a corrected resubmission with the rejected original.
- Add pagination to document lists and history for larger datasets.

### 3. Quality and maintainability

- Add backend unit and integration tests, especially for role permissions and status transitions (for example, an Engineer must not be able to approve a document).
- Add frontend component and end-to-end tests (Playwright or Cypress) covering upload, reject, resubmit and approve.
- Set up CI with GitHub Actions to build, lint and test on every pull request.
- Provide a `docker-compose.yml` so the whole stack runs locally with one command.
- Add structured logging and a health-check endpoint for monitoring.

### 4. User experience

- Send email notifications in addition to in-app notifications.
- Add bulk actions for Managers, such as approving or rejecting several documents at once.
- Support drag-and-drop uploads with progress indicators.
- Improve accessibility (keyboard navigation, screen-reader labels) and double-check right-to-left layouts across all pages in Arabic.
- Add sorting options and saved filters to the document list.

### 5. Product roadmap

- Configurable multi-stage approval workflows (for example, Engineer, Team Lead, Manager).
- SLA deadlines, reminders and automatic escalation for overdue reviews.
- Digital signatures on approved documents.
- Advanced audit and compliance reporting, with export to PDF or CSV.
- AI-powered document classification and metadata extraction to pre-fill title, department and document type on upload.
- Integration with enterprise systems such as ERP platforms and single sign-on (SSO).

## Notes

- Use invented sample documents only; do not upload confidential or real company documents.
- The demo accounts and passwords are intended for evaluation and demonstration.
