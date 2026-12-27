# Admin Dashboard

A responsive admin dashboard built with **React, TypeScript, Tailwind CSS and shadcn/ui**, with a small **Node.js, Express and MongoDB** API. Sign-in is handled by **Supabase**.

## What it does

- Email sign-up, sign-in and password reset with Supabase
- Dashboard and profile pages that need a signed-in session
- Billing page: invoices loaded from the API, search by customer, filter by status, revenue and overdue totals, and a revenue chart
- Analytics and sales views with charts, using sample data
- Light and dark themes, responsive layout

## Not finished yet

- The "New Invoice" dialog has no form fields and does not save
- There is no role-based access: a user's role is stored but not checked
- The API endpoints do not check who is calling, so run it locally only

## Tech stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Recharts, Supabase Auth
- **Backend:** Node.js, Express, TypeScript, MongoDB (Mongoose)

## Project structure

```
src/            Frontend (pages, components, hooks, sample data)
backend/src/    API server and Mongoose models
```

## Getting started

```bash
git clone https://github.com/abdu1478/admin-dashboard-v1.0.git
cd admin-dashboard-v1.0
```

Backend (create `backend/.env` first):

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

```bash
cd backend
npm install
npm run dev
```

Frontend, in a second terminal from the project root (create `.env` first):

```
VITE_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
VITE_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

```bash
npm install
npm run dev
```

## License

MIT

## Contact

Abdurahman Seid: abduseid14789@gmail.com
