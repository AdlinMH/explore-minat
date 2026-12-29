# Jelajah Minat (Explore Your Interests)

A career-interest quiz for Indonesian vocational high school students, with a private dashboard for the presenter. Built with Next.js, TypeScript and PostgreSQL.

Students answer 24 short questions and see which of 8 digital work fields interest them most, such as web development, design, or testing. The app is in Indonesian.

The quiz is a conversation starter. It is **not** a validated psychological or ability test.

## Features

**For students**

- A step-by-step quiz that keeps unfinished answers in the browser tab
- Results with the reasons each field was suggested
- A follow-up question when the top fields are still tied
- Private results: only the browser that sent the answers can open them

**For the presenter**

- PIN login with sessions that expire after 8 hours
- Charts, filters by class and date, and name search
- Excel and CSV export
- Class management

## How it works

1. The browser sends the 24 answers to a Next.js Server Action.
2. The server checks the request origin and validates the data with Zod.
3. The server calculates the scores again. It never trusts scores from the browser.
4. The result is saved in PostgreSQL. The browser never connects to the database directly.

### Scoring

Each field has 3 questions, scored from 1 to 5. Only fields above the student's own average are highlighted.

If fields tie for first place, the app compares them in this order:

1. Fields the student mentioned in the "other interests" text
2. Number of "very interested" answers
3. Number of answers scored 4 or 5
4. The student's own choice

The rules are in [`src/lib/scoring.ts`](src/lib/scoring.ts), with tests in [`tests/unit/scoring.test.ts`](tests/unit/scoring.test.ts).

### Security and privacy

- The PIN is stored as a scrypt hash. Session tokens are stored only as SHA-256 hashes.
- Login and quiz submissions have rate limits stored in the database.
- Sending the same submission twice does not create a duplicate.
- Exports protect against spreadsheet formula injection.
- Row Level Security is on, and public database roles have no access.

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui, Recharts, Zod, Supabase PostgreSQL, Vitest and Vercel.

## Run it locally

You need Node.js 20.9 or newer and a PostgreSQL database.

1. Install the packages and create your settings file:

   ```bash
   npm install
   cp .env.example .env.local
   ```

2. Run `npm run hash-pin` to create the admin PIN hash.
3. Add `DATABASE_URL` and `ADMIN_PIN_HASH` to `.env.local`. For a database on your own computer, use `127.0.0.1` or `localhost` in the URL.
4. Run the SQL files in `supabase/migrations/` in order, then `supabase/seed.sql`.
5. Start the app with `npm run dev`.

## Tests

```bash
npm test
```

There are 95 tests: 76 unit tests, and 19 database tests that run only when `TEST_DATABASE_URL` points to a local PostgreSQL database. They cover scoring, validation, statistics, exports, login, rate limits and access to results.

Other checks: `npm run lint`, `npm run typecheck` and `npm run build`.

## Known limits

- Names are not verified, so one student can answer more than once.
- Results can be reopened only in the same browser, for 30 days.
- The questions have not been scientifically validated.

## How it was built

I built this project with help from Claude, an AI coding assistant.

The detailed setup and deployment notes in Indonesian are in [`README.id.md`](README.id.md).
