# BrickTrack
Track every site, worker, material and permit in Nairobi. Built with TanStack Start + React.

## Run it
```bash
npm i @tanstack/react-start @tanstack/react-router @tanstack/react-query react react-dom \
      drizzle-orm better-sqlite3 argon2 zod exceljs jspdf jspdf-autotable
npm i -D vite @vitejs/plugin-react typescript drizzle-kit tsx @types/react @types/react-dom @types/better-sqlite3 @types/node
mkdir data && npm run db:push
npm run seed -- "My Company Ltd" you@company.co.ke "Your Name" "a-long-passphrase"
npm run dev
```
TanStack Start is evolving quickly. If an import name differs in your installed version
(e.g. `inputValidator`, `useSession`, the Vite plugin path), check the current TanStack Start docs.

## Security built in
- Passwords hashed with argon2id; same error for unknown email and wrong password; account lock for 15 min after 5 failures.
- Session cookie is httpOnly, SameSite=Lax, Secure in production, expires after 8 hours; session reset on login.
- Every server function re-checks the user from the database; roles (owner / manager / viewer) enforced on the server.
- Multi-tenant isolation: `orgId` is taken from the signed-in user, never from the request. Site ids are verified to belong to that org.
- All input validated with zod. Queries go through Drizzle (parameterised, no string-built SQL).
- Excel export neutralises formula injection. React escapes output (no raw HTML anywhere).
- Audit log of logins, creates, deletes and exports. No national ID numbers stored (Data Protection Act, 2019).

## Before going live
1. Serve over HTTPS only, and add headers at your proxy: `Content-Security-Policy`, `Strict-Transport-Security`,
   `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, `X-Frame-Options: DENY`.
2. Rate-limit `/_serverFn/*` at the proxy (per-account lockout exists, per-IP limiting does not).
3. Move SQLite to Postgres if several people write at once; back up the database daily.
4. Self-host the font if you want a strict CSP; run `npm audit`; register with the ODPC if you process personal data.

## Colours (60-30-10)
60% concrete neutrals for backgrounds and cards, 30% deep slate for sidebar, headings and table heads,
10% hi-vis yellow only for the main action and the page you are on.
# bricktrack
