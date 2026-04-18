# gc-ccs-event-pay

A web-based payment portal for CCS students at Gordon College to submit and track event-based payments — with real-time transaction validation, global duplicate detection, and centralized event management.

---

## Features

- **Student Portal** — submit transaction references (GCash, Maya, bank), attach proof of payment, and track status per event
- **Cross-Event Duplicate Detection** — every transaction number is checked globally across all events before acceptance
- **Event Management** — admins create and manage events, fees, deadlines, and payment categories
- **Admin Verification Dashboard** — review, approve, or reject submitted payments with a full audit trail
- **Real-Time Status Updates** — pending, confirmed, and rejected statuses reflect instantly on the student dashboard
- **Role-Based Access Control** — student and admin permissions enforced at the database level via Row Level Security

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS |
| Auth | Supabase Auth |
| Database | PostgreSQL via Supabase |
| Backend | Supabase BaaS + Edge Functions |
| Payments | PayMongo |
| Hosting | Vercel + Supabase |

---

## Getting Started

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com) project
- A [PayMongo](https://paymongo.com) account

### Installation

```bash
git clone https://github.com/your-org/gc-ccs-event-pay.git
cd gc-ccs-event-pay
npm install
```

Copy `.env.example` to `.env.local` and fill in your own credentials.

### Run Locally

```bash
npm run dev
```

---

## Project Structure

```
gc-ccs-event-pay/
├── src/
│   ├── components/        # Shared UI components
│   ├── features/
│   │   ├── auth/          # Login, signup, protected routes
│   │   ├── events/        # Event listing and detail pages
│   │   ├── payments/      # Payment submission and status tracking
│   │   └── admin/         # Admin dashboard, verification, reports
│   ├── lib/
│   │   ├── supabase.ts    # Supabase client
│   │   └── paymongo.ts    # PayMongo helpers
│   ├── types/             # Shared TypeScript types
│   └── main.tsx
├── supabase/
│   ├── migrations/        # Database schema migrations
│   └── functions/         # Edge Functions (webhook, validation)
├── .env.example
└── README.md
```

---

## Database Schema

```
students     → id, name, student_no, email
events       → id, name, description, fee, deadline
payments     → id, student_id, event_id, transaction_no, status, proof_url
audit_log    → id, payment_id, action, performed_by, timestamp
```

The `transaction_no` column carries a **global unique constraint** — the primary mechanism for cross-event duplicate prevention.

---

## Pull Request Workflow

```
main            ← production-ready, protected
└── develop     ← integration branch
    └── feat/*  ← feature branches (PRs target develop)
```

All PRs require at least one reviewer approval before merging into `develop`. Direct commits to `main` are disabled.

---

## Contributing

1. Branch off `develop` using the naming convention `feat/short-description`
2. Follow the existing TypeScript and component patterns
3. Write meaningful commit messages
4. Open a pull request targeting `develop` with a clear description

---

## License

For academic and institutional use — Gordon College, College of Computer Studies.
