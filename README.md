# GATE CS PYQ Practice Platform (2022–2026) — GATE 2028 Prep

A complete, full-stack GATE Computer Science Previous Year Questions (PYQ) practice web application built with **Next.js (App Router), TypeScript, Tailwind CSS, Prisma ORM, PostgreSQL (Neon), Recharts, KaTeX, IndexedDB, PWA, and Web Push API**.

## Key Features

1. **Strict Single-MCQ Practice Engine (Server-Validated)**
   - Displays **only one MCQ at a time** with options A, B, C, and D.
   - **Never exposes `correctOption` or `explanation` in frontend payloads** until the user submits the correct answer.
   - Wrong attempts highlight in **red** and let you retry without revealing the right answer.
   - **Next Question stays disabled** until the correct answer is selected — zero skip option.
   - Refreshing the page preserves your exact active unanswered question and wrong selections (backed by PostgreSQL + IndexedDB/LocalStorage).
   - Once solved, the correct option highlights in **green** and unlocks the step-by-step explanation, concepts, formulas, shortcuts, and source reference.

2. **Authentic 2022–2026 GATE CS Question Bank (257 Verified MCQs)**
   - Covers all **8 official GATE CS papers**: 2022 (CS), 2023 (CS), 2024 (CS1, CS2), 2025 (CS1, CS2), and 2026 (CS1, CS2).
   - Covers all **13 GATE CS subjects** including General Aptitude, Engineering Mathematics, Discrete Mathematics, Digital Logic, COA, C Programming, Data Structures, Algorithms, Theory of Computation, Compiler Design, Operating Systems, DBMS, and Computer Networks.
   - **Sources & Attribution**:
     - Official Master Question Papers & Final Answer Keys from **IIT Kharagpur (2022)**, **IIT Kanpur (2023)**, **IISc Bengaluru (2024)**, **IIT Roorkee (2025)**, and **IIT Guwahati (2026)**.
     - Subject/topic classification, 2022–2023 LaTeX formatting, and topic-wise key concepts/formulas from **GATE Overflow (`GATEOverflow/GO-PDFs`)** and **GateR (`khushit-shah/gater-frontend`)**.
   - Transparently tracks paper coverage in the `PaperCoverage` table (see **Analytics -> Paper Coverage**) and includes a built-in **Verified PYQ JSON Importer** in **Settings** instead of generating fake questions.

3. **Daily Target, Carry-Forward, Streaks & Smart Spaced Repetition**
   - Default daily target of **30 MCQs** (customizable in Settings).
   - Incomplete daily targets automatically **carry forward** to the next day.
   - Accuracy is calculated strictly from **first attempts** (`isFirstAttempt = true`) so repeated retries never inflate your accuracy.
   - Incorrect answers are automatically scheduled for spaced repetition at **1, 3, 7, 15, and 30 days**.

4. **Installable PWA & Web Push Notifications**
   - Custom Service Worker (`public/sw.js`) and Web App Manifest (`public/manifest.json`).
   - VAPID-authenticated Web Push API (`/api/push/subscribe` and `/api/push/notify`) with Vercel Cron support (`vercel.json`).

---

## Environment Variables (`.env`)

Copy `.env.example` to `.env`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@ep-your-project-pooler.region.aws.neon.tech/neondb?sslmode=require"
DIRECT_URL="postgresql://USER:PASSWORD@ep-your-project-pooler.region.aws.neon.tech/neondb?sslmode=require"

NEXT_PUBLIC_VAPID_PUBLIC_KEY=""
VAPID_PRIVATE_KEY=""
VAPID_SUBJECT="mailto:your-email@example.com"
CRON_SECRET="your-random-cron-secret"
```

Generate VAPID keys anytime via:

```bash
npm run vapid:generate
```

---

## Local Development

### Option A: Zero-Config Local PostgreSQL (PGlite)

If you don't have a local Postgres server installed:

1. Start the bundled local PostgreSQL wire-protocol server:
   ```bash
   npm run db:local
   ```
2. In a second terminal, push the schema and seed the 257 verified PYQs:
   ```bash
   npx prisma db push
   npm run db:seed
   npm run dev
   ```

### Option B: Direct Neon PostgreSQL Connection

1. Put your Neon pooled `DATABASE_URL` and direct `DIRECT_URL` in `.env`.
2. Push schema, seed data, and start:
   ```bash
   npx prisma db push
   npm run db:seed
   npm run dev
   ```

---

## Step-by-Step Deployment to Vercel + Neon (Free Tier)

1. **Create a Free Neon PostgreSQL Database**
   - Sign in at [console.neon.tech](https://console.neon.tech) and create a new project (`gate-cs-pyq`).
   - Copy the **Pooled connection string** (`DATABASE_URL`) and the **Direct connection string** (`DIRECT_URL`).

2. **Push Schema & Seed Your Neon Database**
   - Locally set `DATABASE_URL` and `DIRECT_URL` in `.env` to your Neon strings, then run:
     ```bash
     npx prisma db push
     npm run db:seed
     ```

3. **Generate VAPID Keys for Web Push**
   - Run `npm run vapid:generate` and save `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, and `VAPID_SUBJECT`.

4. **Deploy to Vercel**
   - Push this repository to GitHub/GitLab/Bitbucket.
   - Open [vercel.com/new](https://vercel.com/new), import the repository, and select **Next.js** framework preset.
   - Add all environment variables from `.env` (`DATABASE_URL`, `DIRECT_URL`, `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`, `CRON_SECRET`) in **Project Settings -> Environment Variables**.
   - Click **Deploy**. Vercel runs `prisma generate && next build` automatically.
   - Note: `vercel.json` configures a daily cron job calling `/api/push/notify` at `14:30 UTC` (`20:00 IST`) to send Web Push reminders for incomplete daily targets and pending revisions.

5. **Install on Mobile (PWA)**
   - Open your deployed Vercel URL in Chrome (Android) or Safari (iOS), tap **Add to Home Screen**, then visit **Settings** to enable Web Push notifications.
