# Hriday Design Studio AI

A design marketplace where **you upload and manage the designs yourself**. Customers browse the store, submit custom-design requests, and place orders. There is no customer-facing AI image generator in this version.

## Features
- Responsive premium dark-blue / purple storefront
- Design categories and search
- Admin login, upload design image, title, category, price and description
- Customer custom-design request form
- Customer order submission and order tracking
- Supabase Auth, Database and Storage
- Demo mode when Supabase is not configured (browser local storage only)
- Payment status remains pending until a real payment provider is integrated

## Setup
1. Create a Supabase project: https://supabase.com
2. In Supabase → SQL Editor, run `supabase/schema.sql`.
3. In Supabase → Storage, create a **public** bucket named `designs`.
4. Copy `.env.example` to `.env` and fill:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY` (public anon key only)
5. Install Node.js 20+, then run:
   ```bash
   npm install
   npm run dev
   ```
6. Register an account on the site. Make your account admin using SQL Editor:
   ```sql
   update public.profiles set role = 'admin'
   where email = 'YOUR_LOGIN_EMAIL';
   ```
   Do not make customer accounts admin.
7. Deploy to Vercel: import your GitHub repository, set the two environment variables, build command `npm run build`, output folder `dist`.

## Android + GitHub
- Open github.com in Chrome and enable Desktop site.
- Create a repository named `hriday-design-studio-ai`.
- Upload the project files/folders (or use GitHub Codespaces if available).
- Commit changes, then import the repository in Vercel.
- Vercel hosts the frontend. Supabase provides authentication, database and file storage.

## Payments
This starter records orders with `payment_status = 'pending'`. It does not yet charge customers or verify bKash/Nagad/Rocket transactions. To accept real payments, obtain merchant credentials and implement the official server-side checkout and callback/verification flow. Never expose merchant secrets in frontend code or treat a payment screenshot as proof.

## Production checklist
- Configure Supabase Auth email settings and allowed redirect URLs.
- Add your own designs that you have the right to sell.
- Add Terms, Privacy, Refund and licensing pages.
- Configure a real payment gateway before accepting paid orders.
- Test admin permissions and file upload before launch.
