# K-Allied Platform

K-Allied Platform is a responsive React application combining a public company website with authenticated dashboards for clients, staff, and administrators.

## Highlights

- Public company, features, partners, projects, and contact pages
- Authentication, password reset, protected routes, and role-aware navigation
- Client, staff, and admin dashboard experiences
- Project, procurement, profile, notification, and chat workflows
- Operational charts and reusable API, layout, sidebar, and UI components

## Stack

React 19 · TypeScript · Vite · React Router · Axios · Socket.IO Client · Tailwind CSS · Radix UI · Recharts

## Run locally

```bash
npm install
npm run dev
```

Set the API base URL and client configuration in a local `.env` file. Use `npm run build`, `npm run preview`, and `npm run lint` for production checks.

`src/pages` contains views, `src/components` shared UI, `src/api` backend integrations, and `src/context` application-wide state.
