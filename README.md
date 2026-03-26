# Hourly Halo

Freelancer time tracking and invoicing — start a timer, stop it, send a PDF invoice.

**Live:** https://hourly-halo.vercel.app

---

## What it does

- **Real-time timer** — start/stop/split a running timer; one active timer per account
- **Manual time entries** — log past work with custom start/end times
- **Timer rounding** — automatically rounds entries up to the nearest N minutes (user-configurable)
- **Idle detection** — periodic activity prompts remind you to log what you're working on
- **Client & project management** — clients have billing emails and default hourly rates; projects can override those rates
- **Task tagging** — categorize time entries with reusable tasks; tasks carry a default billable flag
- **Invoice generation** — select a client and date range, group unbilled time entries into line items, apply tax, generate a PDF
- **Email invoices** — send the PDF directly to the client's billing email via Resend
- **Invoice lifecycle** — draft → sent → paid → void status tracking
- **Reports** — earnings and hours breakdowns by client/project/date range
- **Dark mode** — system-aware theme with manual toggle
- **Per-user data isolation** — all data is scoped by Row Level Security; users never see each other's records

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend framework | React 18 + TypeScript + Vite |
| UI components | shadcn/ui (Radix UI primitives) |
| Styling | Tailwind CSS 3 |
| Routing | React Router DOM 6 |
| Data fetching | TanStack Query 5 |
| Forms | React Hook Form + Zod |
| Charts | Recharts |
| PDF generation | jsPDF + jspdf-autotable |
| Database | Supabase (PostgreSQL + RLS) |
| Auth | Supabase Auth (email/password) |
| Edge functions | Supabase Edge Functions (Deno) |
| Email | Resend API |
| Hosting | Vercel |

---

## Getting started

### Prerequisites

- Node.js 18+ or Bun
- A [Supabase](https://supabase.com) project with the schema applied (see migrations in `supabase/migrations/`)
- A [Resend](https://resend.com) API key for email (optional — only needed to send invoices)

### 1. Clone and install

```sh
git clone <repo-url>
cd hourly-halo
npm install
```

### 2. Set up environment variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<your-supabase-anon-key>
VITE_SUPABASE_PROJECT_ID=<your-project-ref>
```

All three values are found in your Supabase project under **Settings → API**.

### 3. Apply database migrations

```sh
npx supabase db push
```

Or apply the SQL files in `supabase/migrations/` manually via the Supabase SQL editor.

### 4. (Optional) Deploy the email edge function

```sh
npx supabase functions deploy send-invoice
npx supabase secrets set RESEND_API_KEY=<your-resend-key>
```

> Until you verify a domain in Resend, emails can only be sent to the Resend account owner's address. Update the `from` field in `supabase/functions/send-invoice/index.ts` once your domain is verified.

### 5. Run locally

```sh
npm run dev
```

App runs at `http://localhost:5173`.

---

## Usage

1. **Sign up** at `/auth` with an email and password.
2. **Add a client** at `/clients` — set their name, billing email, and default hourly rate.
3. **Add a project** at `/projects` — link it to a client; optionally override the hourly rate.
4. **Track time** at `/timer` — start the timer, select a client/project/task, stop when done.
5. **Create an invoice** at `/invoices` — pick a client and date range, review the grouped line items, then download the PDF or email it directly to the client.

**Settings** (`/settings`) let you configure default currency, tax rate, invoice number prefix, activity prompt frequency, timer rounding, and business info that appears on invoices.

---

## API endpoints

The app has one Supabase Edge Function acting as a backend endpoint:

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/functions/v1/send-invoice` | Builds and emails an invoice PDF to the client's billing address. Body: `{ invoice_id, pdf_base64?, pdf_filename? }`. Requires `Authorization: Bearer <jwt>`. Updates invoice status to `sent` on success. |

All other data operations go directly to Supabase's auto-generated REST/realtime APIs via the JS client.

---

## Repo structure

```
hourly-halo/
├── src/
│   ├── App.tsx                       # Root component — providers, router, protected routes
│   ├── main.tsx                      # React DOM entry point
│   ├── pages/
│   │   ├── Landing.tsx               # Public marketing/landing page
│   │   ├── Auth.tsx                  # Sign up / sign in
│   │   ├── Dashboard.tsx             # Overview: earnings, hours, recent activity
│   │   ├── TimerPage.tsx             # Live timer interface
│   │   ├── TimeEntries.tsx           # List, edit, and delete time entries
│   │   ├── Clients.tsx               # Client CRUD
│   │   ├── Projects.tsx              # Project CRUD
│   │   ├── Invoices.tsx              # Invoice creation, PDF export, email
│   │   ├── Reports.tsx               # Earnings and hours analytics
│   │   └── SettingsPage.tsx          # User preferences and business info
│   ├── components/
│   │   ├── ui/                       # shadcn/ui generated components
│   │   ├── AppLayout.tsx             # Sidebar + content shell
│   │   ├── AppSidebar.tsx            # Nav sidebar with user menu
│   │   ├── MobileNav.tsx             # Bottom nav for mobile
│   │   ├── OnboardingWizard.tsx      # First-run setup wizard
│   │   └── ActivityPromptDialog.tsx  # Idle-detection prompt
│   ├── hooks/
│   │   ├── useAuth.tsx               # Auth context: signUp, signIn, signOut, password reset
│   │   └── useRunningTimer.tsx       # Timer state: start, stop, split, rounding logic
│   └── integrations/supabase/
│       ├── client.ts                 # Supabase client (reads VITE_SUPABASE_* env vars)
│       └── types.ts                  # Generated TypeScript types for all tables
├── supabase/
│   ├── functions/send-invoice/
│   │   └── index.ts                  # Edge function: build + email invoice via Resend
│   └── migrations/
│       ├── 20260213151719_*.sql      # Initial schema: all tables, RLS policies, triggers
│       └── 20260312231313_*.sql      # Added: timer_rounding, business_name, business_address
├── vercel.json                       # SPA rewrite rule (all routes → index.html)
├── vite.config.ts                    # Vite build config
├── tailwind.config.ts                # Tailwind config
└── components.json                   # shadcn/ui config
```

---

## License

MIT
