# Bilibili Personal Dashboard Design

**Date:** 2026-04-01

**Goal:** Build a personal dashboard for tracking a small set of Bilibili creators, focused on follower trends, overall creator trends, and recent video performance.

## Scope

### In Scope

- Import a creator by pasting a Bilibili space URL
- Resolve the creator identifier from the URL
- Store creator metadata locally
- Collect daily creator-level snapshots
- Collect daily snapshots for recent videos
- Show a homepage with highlights and rankings
- Show a creator detail page with trend charts and recent video tables
- Generate a lightweight daily summary view

### Out of Scope

- Live stream revenue tracking
- Live peak audience tracking
- Alerts, notifications, or messaging integrations
- Real-time or minute-level synchronization
- Multi-user accounts and permissions

## Product Direction

This is a personal-use analytics dashboard, not a monitoring platform. The interface should answer:

1. Which monitored creators changed the most today?
2. Which creators are growing fastest over the last 7 to 30 days?
3. Which recent videos are contributing most to growth?

The product should prefer clean summaries and trend comparisons over dense operational controls.

## Architecture

The first version should use a single Next.js application with server-side API routes and a local SQLite database managed through Prisma. A scheduled sync job collects public creator and video data once per day and stores immutable daily snapshots.

The app should be organized around three responsibilities:

- ingestion: import creators and sync creator/video data
- storage: persist normalized entities and daily snapshots
- presentation: render homepage summaries, creator detail trends, and video performance tables

## Tech Stack

- Next.js
- TypeScript
- Prisma
- SQLite
- Tailwind CSS
- Recharts or ECharts for charts
- Zod for request validation

## User Flows

### Import Creator

1. User pastes a `space.bilibili.com/...` URL.
2. The app parses the URL and extracts the creator identifier.
3. The backend fetches creator profile metadata.
4. The UI shows a confirmation card with avatar, name, and current visible metrics.
5. User confirms import.
6. The app stores the creator and triggers an initial sync.

### Daily Sync

1. The scheduler selects all active creators.
2. The app fetches current creator-level stats.
3. The app stores one creator daily snapshot per creator per date.
4. The app fetches the recent videos for each creator.
5. The app upserts new videos and stores one daily snapshot per tracked video per date.
6. The app records success or failure in a sync job log.

### View Dashboard

1. User lands on the homepage.
2. The homepage shows high-level deltas, rankings, and recent activity.
3. User selects one creator from the sidebar or list.
4. The creator detail page shows follower and total-view trends plus recent video performance.

## Pages

### Homepage

The homepage is optimized for a fast daily scan. It should include:

- top summary cards:
  - monitored creator count
  - total follower growth today
  - creators updated today
  - new videos discovered today
- ranking panels:
  - top creators by follower growth today
  - top creators by 7-day growth
  - recently active creators
- monitored creators table:
  - name
  - current followers
  - today follower delta
  - 7-day follower delta
  - total views
  - last published time
  - last sync time

### Creator Detail Page

The detail page should include:

- creator header:
  - avatar
  - name
  - space URL
  - current followers
  - current total views
  - video count
- trend area:
  - follower trend chart with 7D / 30D / 90D
  - total view trend chart with 7D / 30D / 90D
- summary cards:
  - today follower delta
  - 7-day follower delta
  - 30-day follower delta
  - videos published in the last 30 days
- recent videos table:
  - title
  - published time
  - views
  - likes
  - coins
  - favorites
  - replies
  - daily view delta
  - simple engagement rate

### Daily Summary Page

The daily summary is a compact report page that highlights:

- creators with new uploads today
- largest follower growth today
- videos with strongest view delta today

## Data Model

### creators

- `id`
- `mid`
- `name`
- `avatar`
- `spaceUrl`
- `isActive`
- `createdAt`
- `updatedAt`

Constraint:

- unique `mid`

### creator_daily_stats

- `id`
- `creatorId`
- `date`
- `followerCount`
- `totalViewCount`
- `videoCount`
- `createdAt`

Constraint:

- unique `creatorId + date`

### videos

- `id`
- `creatorId`
- `bvid`
- `aid`
- `title`
- `cover`
- `publishedAt`
- `durationSeconds`
- `createdAt`
- `updatedAt`

Constraint:

- unique `bvid`

### video_daily_stats

- `id`
- `videoId`
- `date`
- `viewCount`
- `likeCount`
- `coinCount`
- `favoriteCount`
- `replyCount`
- `createdAt`

Constraint:

- unique `videoId + date`

### sync_jobs

- `id`
- `type`
- `targetId`
- `status`
- `startedAt`
- `finishedAt`
- `errorMessage`

## Data Collection Strategy

The product should track a small number of creators, so a once-daily sync is enough for version one. The system should keep one snapshot per day per creator and per tracked video. Snapshots are append-only for historical analysis.

For creator sync:

- fetch the creator profile and current aggregate metrics
- write that day's creator snapshot if it does not already exist

For recent videos:

- fetch the recent video list for the creator
- upsert videos by `bvid`
- track the most recent 20 videos by default
- write that day's video snapshot for each tracked video

## Derived Metrics

The UI should compute or present:

- today follower delta
- 7-day follower delta
- 30-day follower delta
- today view delta per video
- simple engagement rate:
  - `(likeCount + coinCount + favoriteCount + replyCount) / max(viewCount, 1)`

## Error Handling

The app should fail visibly but safely:

- invalid Bilibili URLs should return validation errors
- sync failures should be logged in `sync_jobs`
- partial sync failures for one creator should not stop the full daily run
- pages should render empty states instead of breaking when a creator has little history

## Testing Strategy

The first version should include:

- unit tests for URL parsing and normalization
- unit tests for metric delta helpers
- API route tests for import validation
- API route tests for creator detail data shaping
- integration coverage for Prisma writes in sync services

## Future Expansion

The design intentionally leaves room for a second phase:

- live room metadata tables
- live session snapshots
- notification rules

Those should be added as new modules without changing the phase-one creator and video tables.
