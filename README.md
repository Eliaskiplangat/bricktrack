## What is BrickTrack?

Running a construction site means keeping track of dozens of moving parts: who is on site, what they are paid, what materials were bought and from whom, and which approvals are still outstanding. Most of this lives in notebooks, WhatsApp threads and loose receipts.

BrickTrack puts it all in one secure web app. Managers record costs as they happen and download a clean report in Excel or PDF whenever an owner, accountant or lender asks for one. All amounts are in Kenya shillings (KES).

## Features

| Area | What you can do |
| --- | --- |
| **Sites** | Manage several sites at once, each with a location, budget and status. |
| **Workers** | Record each worker's trade, site, daily rate and days worked. Labour cost is calculated automatically. |
| **Materials** | Log every purchase with supplier, quantity, unit price and 16% VAT. Totals are calculated for you. |
| **Permits** | Track county approvals, NCA, NEMA, OSHA and utility connections with fees, status and expiry dates. |
| **Overview** | See total spend and spend per site against budget. Permits close to expiry are flagged. |
| **Reports** | Download everything as an Excel workbook or a PDF. |
| **Team access** | Three roles: *owner*, *manager* (can edit) and *viewer* (read only). |

## Built with

- [TanStack Start](https://tanstack.com/start), [Router](https://tanstack.com/router) and [Query](https://tanstack.com/query) for the full-stack framework
- [React](https://react.dev) for the interface
- [Drizzle ORM](https://orm.drizzle.team) with SQLite for data
- [Zod](https://zod.dev) for input validation
- [argon2](https://github.com/ranisalt/node-argon2) for password hashing
- [ExcelJS](https://github.com/exceljs/exceljs) and [jsPDF](https://github.com/parallax/jsPDF) for reports

## Getting started

### Requirements

- Node.js 20 or newer
- A C/C++ build toolchain if your platform has no prebuilt binaries for `argon2` or `better-sqlite3` (Xcode Command Line Tools on macOS, Visual Studio Build Tools on Windows, `build-essential` on Linux)

### Installation

```bash
git clone <your-repository-url>
cd bricktrack
npm install
```

### Configuration

Copy the example environment file and set a session secret of at least 32 characters:

```bash
cp .env.example .env
openssl rand -base64 48   # paste the output as SESSION_SECRET in .env
```

| Variable | Description | Default |
| --- | --- | --- |
| `SESSION_SECRET` | Secret used to sign and encrypt session cookies. Required. | none |
| `DATABASE_URL` | Path to the SQLite database file. | `./data/app.db` |

Never commit your `.env` file.

### Set up the database and first user

```bash
mkdir data
npm run db:push
npm run seed -- "Your Company Ltd" you@company.co.ke "Your Name" "a-long-passphrase"
```

The seed command creates your company and its owner account. Passwords must be at least 12 characters.

### Run it

```bash
npm run dev
```

Open <http://localhost:3000> and sign in with the account you just created.

### Production build

```bash
npm run build
npm start
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server with hot reload |
| `npm run build` | Builds the app for production |
| `npm start` | Runs the production build |
| `npm run db:push` | Creates or updates database tables from `src/db/schema.ts` |
| `npm run seed` | Creates a company and its owner account |

## Project structure

```
src/
  db/          Database schema and connection
  server/      Authentication, permissions and server functions
  routes/      Pages (sign-in, overview, sites, workers, materials, permits)
  lib/         Shared labels and formatting
  styles.css   Design tokens and styles
public/        Logo and favicon
scripts/       Seed script
```

## Security

BrickTrack handles payroll and supplier data, so security is built in rather than added later.

- **Passwords** are hashed with argon2id. Sign-in errors never reveal whether an email exists, and an account locks for 15 minutes after 5 failed attempts.
- **Sessions** use an httpOnly, SameSite cookie that is HTTPS-only in production and expires after 8 hours. The session is reset on every sign-in.
- **Permissions** are enforced on the server for every action. Hiding a button is never the only protection.
- **Company isolation:** every record belongs to one company. The company is taken from the signed-in user, never from the request, so one company can never read or change another's data.
- **Input validation:** all data from the browser is validated with Zod, and database access goes through parameterised queries.
- **Safe exports:** spreadsheet cells that could run as formulas are neutralised.
- **Audit log:** sign-ins, additions, deletions and exports are recorded.
- **Privacy:** national ID numbers are deliberately not stored, in line with the Kenya Data Protection Act, 2019.

### Before you deploy

1. Serve the app over HTTPS only.
2. Add security headers at your proxy: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin` and `X-Frame-Options: DENY`.
3. Rate-limit requests per IP address at your proxy. Per-account lockout is built in, but per-IP limiting is not.
4. Back up the database daily. For several simultaneous writers, move from SQLite to PostgreSQL.
5. Run `npm audit` regularly and keep dependencies up to date.

To report a vulnerability, please email the maintainers privately instead of opening a public issue.

## Design

The interface follows the 60-30-10 colour rule:

- **60%** concrete-grey neutrals for backgrounds and cards
- **30%** deep slate for the sidebar, headings and table headers
- **10%** hi-vis yellow, reserved for the main action on each screen and the current page

Text is large, buttons are at least 44px tall, focus is always visible, and status is never shown by colour alone.

## Roadmap

- [ ] Invite and manage team members
- [ ] Daily attendance for workers
- [ ] Payroll with NSSF, SHIF and Housing Levy deductions
- [ ] Edit existing records
- [ ] Supplier payments and purchase orders
- [ ] Progress photos per site

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

## License
