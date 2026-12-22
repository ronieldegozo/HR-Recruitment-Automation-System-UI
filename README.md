# RecruitFlow frontend

A responsive Next.js workspace connected to the Quarkus API.

## Run locally

The default backend is the Render deployment at
`https://hr-recruitment-automation-system.onrender.com`.
The frontend runs locally on port 3000.

```powershell
npm ci
npm run dev
```

Open http://localhost:3000 and sign in with an existing account.

The browser sends requests to the local Next.js proxy. For example,
`/api/backend/api/v1/auth/login` is forwarded to
`https://hr-recruitment-automation-system.onrender.com/api/v1/auth/login`.

## Change the backend

Set `API_BASE_URL` in `.env.local` to override the default. Use the
server origin only, without `/api/v1` or `/auth/login`.

```dotenv
API_BASE_URL=http://localhost:8080
```

Restart Next.js after changing the value. For a local Quarkus backend, follow
[backend repository](https://github.com/ronieldegozo/HR-Recruitment-Automation-System). Requests to the Render
backend can change live data when you use write actions.

## Workspace access

- Super Admin can create accounts, change roles, delete accounts and view the Manager and Recruiter directories.
- Manager can manage owned stores, assign Team Leads and Recruiters, transfer stores and view available recruiters.
- Team Lead can view assigned stores and recruiter progress and assign available recruiters to their stores.
- Recruiter can submit and view self-reported progress. Applicant and AI-extracted data screens are deferred.

Super Admin account management uses `GET /api/v1/admin/users` and the protected role and deletion endpoints. Deploy the matching Quarkus backend before using these features.

The theme switch saves the light or dark preference locally. The access token is kept in browser session storage until sign-out or expiry. Sign in again after expiry or a role change. Quarkus enforces permissions.

## Checks

```powershell
npm run typecheck
npm run check:architecture
npm run build
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for request tracing, [AGENTS.md](AGENTS.md) for editing guidance, and the [backend repository](https://github.com/ronieldegozo/HR-Recruitment-Automation-System) for contracts.
