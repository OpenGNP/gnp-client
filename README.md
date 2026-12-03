# gnp-client

The web app for **OpenGNP**: create feedback forms, collect responses, and read AI-grouped topics, sentiment, and trends on a dashboard. Built with React, TypeScript, Vite, and Tailwind CSS.

Set up [gnp-server](../gnp-server) (and ideally [gnp-ai](../gnp-ai)) first: the app needs the API running.

## Prerequisites

| Tool | Version | Check |
| --- | --- | --- |
| [Bun](https://bun.com/docs/installation) | 1.3+ | `bun --version` |
| gnp-server | running on http://localhost:3000 | `curl http://localhost:3000/api/health` |

## Installation

### 1. Install dependencies

```bash
cd gnp-client
bun install
```

### 2. Configure environment

```bash
cp .env.example .env
```

The defaults work locally, including Microsoft sign-in with the project's app registration:

```bash
VITE_API_URL=http://localhost:3000/api
VITE_MSAL_CLIENT_ID=6222f907-9a19-4a54-a82e-734c2d41dbd9
VITE_MSAL_TENANT_ID=common
```

These must match `MICROSOFT_CLIENT_ID` and `MICROSOFT_TENANT_ID` in gnp-server's `.env` (they do by default).

### 3. Start the app

```bash
bun run dev
```

Open http://localhost:5173.

## Using the app

1. Click **Sign in with Microsoft** and sign in with any Microsoft account (work, school, or personal). Your account is created on first sign-in.
2. Create a form: in the sidebar click **Create → Create form**, add a question, and click **Publish**.
3. Open the form link in another tab and submit a response. It appears on the form's dashboard.
4. After running [gnp-ai](../gnp-ai), open http://localhost:5173/demo to see the topics, sentiment, and trends the AI found in the 214 demo responses.

### Signing in without Microsoft

Admin accounts can sign in with email and password at http://localhost:5173/login/email. gnp-server's `bun run seed:dashboard` creates a local admin (`admin@sit.kmutt.ac.th`, password `mock-hashed-password`) that owns a sample survey with a full dashboard. Use it on your local database only.

### Using your own Microsoft app registration

Create a Single-page application in Microsoft Entra ID, add `http://localhost:5173/redirect.html` as a redirect URI, and put its client ID in both `.env` files. Leave `VITE_MSAL_CLIENT_ID` empty to hide the Microsoft button and show the email form on `/login` instead.

## Scripts

| Command | What it does |
| --- | --- |
| `bun run dev` | Start the dev server on port 5173 |
| `bun run build` | Type-check and build for production into `dist/` |
| `bun run preview` | Serve the production build |
| `bun run test` | Run unit tests (Vitest) |
| `bun run lint` | Run ESLint |
| `bun run test:e2e` | Run browser tests (Playwright); see [e2e/README.md](e2e/README.md) |

## Project structure

```
src/
  api/         API calls and React Query hooks
  components/  UI, grouped by area (dashboard, forms, navigation, ui primitives)
  pages/       one component per route
  lib/         auth, API client, helpers
  data/        types and sample data
qa-testing/    unit tests
e2e/           browser tests
```

## Deployment

Production is built into an nginx Docker image ([Dockerfile](Dockerfile)); see [gnp-server/deploy/README.md](../gnp-server/deploy/README.md).
