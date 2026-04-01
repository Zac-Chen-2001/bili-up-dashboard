# Bilibili Dashboard Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a personal Bilibili analytics dashboard that imports creators from Bilibili space URLs, stores daily creator and video snapshots, and renders homepage and creator detail trends.

**Architecture:** Create a single Next.js TypeScript app with Prisma + SQLite for persistence. Keep ingestion code, query shaping code, and UI components separate so daily sync logic can evolve without rewriting the dashboard pages.

**Tech Stack:** Next.js, TypeScript, Prisma, SQLite, Tailwind CSS, Zod, Recharts or ECharts, Vitest or Jest, Testing Library

---

## File Structure

### App and Config

- Create: `package.json`
- Create: `next.config.ts`
- Create: `tsconfig.json`
- Create: `postcss.config.js`
- Create: `tailwind.config.ts`
- Create: `prisma/schema.prisma`
- Create: `.env.example`

### Source Structure

- Create: `src/app/layout.tsx`
- Create: `src/app/page.tsx`
- Create: `src/app/creators/[id]/page.tsx`
- Create: `src/app/daily/page.tsx`
- Create: `src/app/api/creators/import/route.ts`
- Create: `src/app/api/creators/route.ts`
- Create: `src/app/api/creators/[id]/route.ts`
- Create: `src/app/api/creators/[id]/videos/route.ts`
- Create: `src/app/api/sync/run/route.ts`
- Create: `src/app/api/reports/daily/route.ts`
- Create: `src/app/globals.css`

### Domain and Data

- Create: `src/lib/db.ts`
- Create: `src/lib/env.ts`
- Create: `src/lib/bilibili/url.ts`
- Create: `src/lib/bilibili/client.ts`
- Create: `src/lib/bilibili/types.ts`
- Create: `src/lib/metrics.ts`
- Create: `src/lib/queries/dashboard.ts`
- Create: `src/lib/queries/creator-detail.ts`
- Create: `src/lib/services/import-creator.ts`
- Create: `src/lib/services/sync-creator.ts`
- Create: `src/lib/services/sync-all-creators.ts`

### UI Components

- Create: `src/components/sidebar/creator-import-card.tsx`
- Create: `src/components/sidebar/creator-list.tsx`
- Create: `src/components/dashboard/overview-cards.tsx`
- Create: `src/components/dashboard/ranking-panel.tsx`
- Create: `src/components/dashboard/creator-table.tsx`
- Create: `src/components/creator/creator-header.tsx`
- Create: `src/components/creator/trend-chart-card.tsx`
- Create: `src/components/creator/summary-cards.tsx`
- Create: `src/components/creator/recent-videos-table.tsx`
- Create: `src/components/daily/daily-summary.tsx`

### Tests

- Create: `src/lib/bilibili/url.test.ts`
- Create: `src/lib/metrics.test.ts`
- Create: `src/app/api/creators/import/route.test.ts`
- Create: `src/lib/services/import-creator.test.ts`

## Task 1: Scaffold the Next.js project and base styling

**Files:**

- Create: `package.json`
- Create: `next.config.ts`
- Create: `tsconfig.json`
- Create: `postcss.config.js`
- Create: `tailwind.config.ts`
- Create: `src/app/layout.tsx`
- Create: `src/app/globals.css`

- [ ] Step 1: Initialize a Next.js TypeScript app structure with Tailwind CSS and strict TypeScript settings.
- [ ] Step 2: Add a global layout with a two-column dashboard shell and a neutral data-dashboard visual style.
- [ ] Step 3: Run the app locally and verify the shell renders without route errors.
- [ ] Step 4: Commit the scaffold.

## Task 2: Define Prisma schema and database access

**Files:**

- Create: `prisma/schema.prisma`
- Create: `.env.example`
- Create: `src/lib/db.ts`

- [ ] Step 1: Define Prisma models for `Creator`, `CreatorDailyStat`, `Video`, `VideoDailyStat`, and `SyncJob`.
- [ ] Step 2: Add unique constraints for creator/date and video/date snapshot safety.
- [ ] Step 3: Generate Prisma client and run the first migration against SQLite.
- [ ] Step 4: Add a shared database helper for server-side code.
- [ ] Step 5: Commit the schema and migration.

## Task 3: Build Bilibili URL parsing and validation

**Files:**

- Create: `src/lib/bilibili/url.ts`
- Create: `src/lib/bilibili/url.test.ts`

- [ ] Step 1: Write tests for valid space URLs, invalid URLs, and normalized output.
- [ ] Step 2: Implement a parser that accepts common Bilibili space URL forms and extracts `mid`.
- [ ] Step 3: Run the parser tests and confirm the invalid cases fail correctly.
- [ ] Step 4: Commit the parser utility.

## Task 4: Add Bilibili client types and fetch helpers

**Files:**

- Create: `src/lib/bilibili/types.ts`
- Create: `src/lib/bilibili/client.ts`

- [ ] Step 1: Define TypeScript types for the creator profile response and recent video response that the app actually uses.
- [ ] Step 2: Implement fetch helpers with request validation, timeouts, and narrow response mapping.
- [ ] Step 3: Add structured errors so sync failures can be logged without crashing the whole run.
- [ ] Step 4: Commit the client helpers.

## Task 5: Implement creator import service and API route

**Files:**

- Create: `src/lib/services/import-creator.ts`
- Create: `src/app/api/creators/import/route.ts`
- Create: `src/lib/services/import-creator.test.ts`
- Create: `src/app/api/creators/import/route.test.ts`

- [ ] Step 1: Write tests for importing a valid creator URL and rejecting malformed input.
- [ ] Step 2: Implement the import service to parse the URL, fetch creator metadata, and upsert the creator row.
- [ ] Step 3: Return a preview-friendly response payload including creator id, name, avatar, and current visible stats.
- [ ] Step 4: Implement the POST API route with Zod validation.
- [ ] Step 5: Run import tests and commit the import flow.

## Task 6: Implement sync services for creator and video snapshots

**Files:**

- Create: `src/lib/services/sync-creator.ts`
- Create: `src/lib/services/sync-all-creators.ts`

- [ ] Step 1: Implement a service that fetches one creator's current stats and recent videos.
- [ ] Step 2: Upsert recent videos by `bvid`.
- [ ] Step 3: Insert daily creator and video snapshots only once per date.
- [ ] Step 4: Log sync status in `SyncJob`.
- [ ] Step 5: Add a batch service that loops active creators and isolates per-creator failures.
- [ ] Step 6: Commit the sync services.

## Task 7: Add metrics helpers and query shaping

**Files:**

- Create: `src/lib/metrics.ts`
- Create: `src/lib/metrics.test.ts`
- Create: `src/lib/queries/dashboard.ts`
- Create: `src/lib/queries/creator-detail.ts`

- [ ] Step 1: Write tests for day-over-day deltas, range deltas, and simple engagement rate helpers.
- [ ] Step 2: Implement metrics helpers with null-safe behavior for sparse history.
- [ ] Step 3: Build dashboard query functions that assemble homepage cards, rankings, and creator table rows.
- [ ] Step 4: Build creator detail query functions that assemble trend series and recent video rows.
- [ ] Step 5: Commit metrics and query helpers.

## Task 8: Build homepage UI

**Files:**

- Create: `src/app/page.tsx`
- Create: `src/components/sidebar/creator-import-card.tsx`
- Create: `src/components/sidebar/creator-list.tsx`
- Create: `src/components/dashboard/overview-cards.tsx`
- Create: `src/components/dashboard/ranking-panel.tsx`
- Create: `src/components/dashboard/creator-table.tsx`

- [ ] Step 1: Render a dashboard shell with sidebar import card and monitored creator list.
- [ ] Step 2: Add overview cards for creator count, total follower growth today, creators updated today, and new videos today.
- [ ] Step 3: Add ranking panels for today growth, 7-day growth, and recent activity.
- [ ] Step 4: Add the monitored creators table with sortable-friendly columns.
- [ ] Step 5: Verify empty states render cleanly when the database has no creators.
- [ ] Step 6: Commit the homepage UI.

## Task 9: Build creator detail page UI

**Files:**

- Create: `src/app/creators/[id]/page.tsx`
- Create: `src/components/creator/creator-header.tsx`
- Create: `src/components/creator/trend-chart-card.tsx`
- Create: `src/components/creator/summary-cards.tsx`
- Create: `src/components/creator/recent-videos-table.tsx`

- [ ] Step 1: Render the creator header with current metrics and link back to the homepage.
- [ ] Step 2: Add trend chart cards for follower history and total view history with 7D / 30D / 90D controls.
- [ ] Step 3: Add summary cards for today, 7-day, and 30-day growth.
- [ ] Step 4: Add the recent videos performance table with view and engagement metrics.
- [ ] Step 5: Verify sparse-history creators still render without chart crashes.
- [ ] Step 6: Commit the creator detail page.

## Task 10: Build daily summary page and operational sync endpoints

**Files:**

- Create: `src/app/daily/page.tsx`
- Create: `src/components/daily/daily-summary.tsx`
- Create: `src/app/api/creators/route.ts`
- Create: `src/app/api/creators/[id]/route.ts`
- Create: `src/app/api/creators/[id]/videos/route.ts`
- Create: `src/app/api/sync/run/route.ts`
- Create: `src/app/api/reports/daily/route.ts`

- [ ] Step 1: Expose read APIs for creators, creator detail, creator videos, and daily report data.
- [ ] Step 2: Expose a manual sync endpoint for local development and testing.
- [ ] Step 3: Build the daily summary page from the report query output.
- [ ] Step 4: Verify all API responses return stable JSON shapes.
- [ ] Step 5: Commit the report page and API routes.

## Task 11: Add scheduler integration and seed documentation

**Files:**

- Create: `README.md`
- Modify: `.env.example`

- [ ] Step 1: Document how to run local sync manually and how to schedule a once-daily sync.
- [ ] Step 2: Add environment variable documentation for database path and Bilibili request settings.
- [ ] Step 3: Add a small seed or example workflow so the first creator can be imported quickly.
- [ ] Step 4: Commit the operational docs.

## Task 12: Verification and final review

**Files:**

- Modify: any files needed to fix defects found during verification

- [ ] Step 1: Run the test suite for utilities, services, and API routes.
- [ ] Step 2: Run the app locally and test the import flow, homepage, creator detail page, and daily page.
- [ ] Step 3: Run at least one real sync against a sample creator and confirm snapshots are stored.
- [ ] Step 4: Fix any discovered issues and rerun verification.
- [ ] Step 5: Commit the verified state.

## Self-Review

### Spec Coverage

- Import flow: covered by Tasks 3, 4, and 5
- Daily sync and persistence: covered by Tasks 2 and 6
- Homepage and detail pages: covered by Tasks 8 and 9
- Daily summary page: covered by Task 10
- Testing and verification: covered by Tasks 3, 5, 7, and 12

### Placeholder Scan

The plan is intentionally scoped to the version-one creator and video dashboard only. Live data, notifications, and real-time behavior are excluded so the implementation stays focused.

### Type Consistency

Core entities are consistently named `Creator`, `CreatorDailyStat`, `Video`, `VideoDailyStat`, and `SyncJob`, matching the design document and schema task.
