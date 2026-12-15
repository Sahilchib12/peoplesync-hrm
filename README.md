# PeopleSync HRM — Vercel starter

## Included modules
Authentication, employee directory, attendance check-in/out, leave requests and review, timesheets, restricted payroll register, recruitment pipeline, announcements and support tickets.

## 1. Supabase setup
1. Create a project at https://supabase.com/.
2. Run `supabase/schema.sql` in Supabase SQL Editor.
3. Enable Email authentication.
4. Create test users in Authentication > Users.
5. For each user, insert a matching profile using the Auth UUID:

```sql
insert into public.profiles(id,full_name,email,department,role)
values ('AUTH-USER-UUID','Sahil Chib','sahil@example.com','HR','admin');
```
Roles: employee, manager, hr, recruiter, admin. Assign privileged roles only from a trusted admin process. Never allow users to self-assign roles.

## 2. Local run
Install Node.js 20+, then:
```bash
npm install
cp .env.example .env
npm run dev
```
Set VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY in `.env` using Supabase Project Settings > API.

## 3. Deploy to Vercel
1. Push this folder to a GitHub repository.
2. In https://vercel.com/ choose Add New > Project and import the repository.
3. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
4. Add environment variables VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY.
5. Deploy.
6. In Supabase Authentication URL Configuration, set Site URL to the Vercel domain and add it to allowed Redirect URLs.

## Security and production limitations
This is a working starter, not a certified or production-complete HR/payroll product. Do not onboard real employee data until access policies are reviewed and tested. Payroll statutory calculations, bank integrations, payslip generation, manager-to-team hierarchy, MFA enforcement, audit logs, notification delivery, document storage, data retention and privacy/legal review remain to be implemented. Payroll register is read-only and restricted to HR/admin in this starter. Never expose a Supabase service-role key in browser code or VITE_ environment variables.
