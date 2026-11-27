# TenderBabu

Cloud app for contractors working with MES and other government departments: track tenders, awarded projects, documents, staff and payroll.

**Stack:** React + Vite + Tailwind, Supabase (Postgres, Auth, Storage), Vercel.

## Getting started

```bash
npm install
cp .env.example .env   # add your Supabase URL and anon key
npm run dev
```

In Supabase, enable the Google provider (Authentication → Providers) and add your site URL and `http://localhost:5173` to the redirect URLs.

## Design rules

- Data-centric: files are attachments to records.
- Public vs private split: tender details, AOC and comparative chart are public; quoted amount, BOQ, notes, staff, attendance and payroll are private to the firm.
- Permissions enforced with Supabase RLS, not just hidden buttons.
- Unique `tender_id`, unique `(firm_id, raw_tender_id)`, unique `projects.my_tender_id`; `firm_id` on private tables; soft delete; `activity_logs`.

## Roadmap

1. ER diagram
2. Auth and profiles
3. Firms
4. Raw tenders
5. My tenders
6. Status transitions
7. Projects
8. Documents and dispatch register
9. Staff, attendance, payroll
10. Reminders and notifications

Schema migrations live in `supabase/migrations/`.
