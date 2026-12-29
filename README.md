# Project Management App

Workspaces, projects, tasks, comments, team members and email notifications.

| Part | Technology |
|---|---|
| Client (`client/`) | React, Vite, Redux Toolkit, Tailwind CSS |
| Server (`server/`) | Node.js, Express, Prisma |
| Database | Neon (PostgreSQL) |
| Login and workspaces | Clerk |
| Background jobs | Inngest |
| Email | Brevo (SMTP) |

```
Browser -> Client (5173) -> Server (5000) -> Neon
Clerk webhook -> Server -> Inngest -> Neon
Task event    -> Server -> Inngest -> Brevo email
```

## 1. Requirements

- Node.js LTS (22 or newer) and Git
- Accounts: Neon, Clerk (with **Organizations** enabled), Brevo, Inngest, Vercel

Windows PowerShell: if `npm` says "running scripts is disabled", run this once:

```
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

## 2. Get the project

From GitHub:

```
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

Or extract the ZIP and open the folder that contains `client` and `server`.

## 3. Local setup (test keys)

### 3.1 Create `server/.env`

```
DATABASE_URL="postgresql://USER:PASSWORD@HOST-pooler/DB?sslmode=require"
DIRECT_URL="postgresql://USER:PASSWORD@HOST/DB?sslmode=require"

CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx
CLERK_WEBHOOK_SECRET=whsec_xxx

SMTP_USER=your_brevo_smtp_login
SMTP_PASS=your_brevo_smtp_key
SENDER_EMAIL=your_verified_sender@example.com

CLIENT_URL=http://localhost:5173
INNGEST_DEV=1
PORT=5000
```

`CLERK_WEBHOOK_SECRET` is only needed if you test webhooks locally.

### 3.2 Create `client/.env`

```
VITE_CLERK_PUBLISHABLE_KEY=pk_test_xxx
VITE_BASEURL=http://localhost:5000
```

### 3.3 Install (first time only)

```
cd server
npm install
cd ../client
npm install
```

### 3.4 Database (new, empty database only)

```
cd server
npx prisma db push
```

Skip this if your database already has your data.

### 3.5 Run

Terminal 1:

```
cd server
npm run server
```

Terminal 2:

```
cd client
npm run dev
```

Terminal 3 (needed for emails):

```
npx inngest-cli@latest dev -u http://localhost:5000/api/inngest
```

| URL | Expected |
|---|---|
| http://localhost:5000 | `Server is live!` |
| http://localhost:5173 | The app |
| http://localhost:8288 | Inngest dashboard |

Stop with `Ctrl + C`.

## 4. Production setup (live)

**Clerk live keys (`pk_live_`, `sk_live_`) need a domain you own.** A `*.vercel.app` address cannot be used for a Clerk production instance. Without your own domain, keep using test keys (suitable for demos, not for real users).

With a domain: create the Clerk production instance, add the DNS records Clerk shows, enable Organizations, and add the domain to your Vercel client project. A production instance starts with no users.

Use a separate Neon database for production, and run `npx prisma db push` on it once.

### 4.1 Server on Vercel (Root Directory: `server`)

Environment variables:

- `DATABASE_URL`, `DIRECT_URL`
- `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` (live)
- `CLERK_WEBHOOK_SECRET`
- `SMTP_USER`, `SMTP_PASS`, `SENDER_EMAIL`
- `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY`
- `CLIENT_URL` = your client URL, no trailing `/`

Do **not** add `INNGEST_DEV`.

### 4.2 Client on Vercel (Root Directory: `client`)

- `VITE_CLERK_PUBLISHABLE_KEY` (live)
- `VITE_BASEURL` = your server URL, no trailing `/`

### 4.3 Connect services

1. Clerk > Webhooks > add `https://YOUR-SERVER-URL/api/webhooks/clerk` with events `user.created`, `user.updated`, `user.deleted`, `organization.created`, `organization.updated`, `organization.deleted`, `organizationInvitation.accepted`.
2. Copy its Signing Secret into `CLERK_WEBHOOK_SECRET`.
3. Inngest > Apps > sync `https://YOUR-SERVER-URL/api/inngest`.
4. Redeploy after changing any environment variable.

### 4.4 Test

- Sign up and create a workspace, project and task.
- Clerk webhook messages show **Succeeded**.
- Inngest Runs show **Completed**.
- The task assignment email arrives.

## 5. Update the code

```
git add .
git commit -m "Describe your change"
git push
```

Vercel deploys automatically if the project is connected to GitHub.

## 6. Common problems

| Problem | Fix |
|---|---|
| `DATABASE_URL is missing` | Check `server/.env` |
| `Missing Publishable Key` | Check `client/.env`, restart `npm run dev` |
| CORS error | `CLIENT_URL` must match the client address exactly |
| No data | Check that the server is running and `VITE_BASEURL` is correct |
| No email | Check Inngest Runs, Brevo values and the spam folder |

## Security

- Never commit `.env` files (they are already in `.gitignore`).
- Never put secret keys in `client/.env`.
- If a key leaks, create a new one and update it everywhere.
