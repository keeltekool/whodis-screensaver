# Daily Five — Concept & Build Plan

> Status: RAW IDEA — not yet approved for build
> Created: 2026-04-18

## Concept

Daily email-driven celebrity guessing game. Same 5 celebrities for all subscribers each day. One attempt. Leaderboard-based competition.

## Loop

1. **Morning email** → "Daily Five #8 is live" → link to play
2. **Play on web** → same 5 celebrities, same game mechanics (grid reveal, hints, scoring 0-15)
3. **Results screen** → your score + live leaderboard of today's players
4. **Compounding leaderboards** → daily, weekly (rolling 7-day), monthly
5. **Share card** → emoji grid + score + rank → viral distribution

## Why Email, Not Just a URL

- WHO DIS? doesn't have Wordle's millions of organic players
- Email = push mechanism, guarantees daily engagement
- Shared seed only matters when players can compare — leaderboard requires knowing who played
- One subscription covers both Deathmatch Daily + Daily Five (doubles subscriber value)

## Game Mechanics (identical to existing THE GAME)

- 5 rounds, each round: B&W celebrity photo behind 6-square grid
- Tap squares to reveal, 2 hints available
- Scoring: 3 pts (no hints) → 2 pts (1 hint) → 1 pt (2 hints) → 0 (wrong/give up)
- Max score: 15
- **Difference from current game:** seeded (same for everyone), one attempt per day, locked after play

## Leaderboards

| Timeframe | Logic |
|-----------|-------|
| **Daily** | Today's score ranked among all players |
| **Weekly** | Rolling 7-day cumulative score |
| **Monthly** | Calendar month cumulative, "Hall of Fame" potential |

## Share Card Format

```
WHO DIS? Daily Five #8 — 12/15 (#3 today)

🟨🟨🟨 (3pts)
🟨🟨⬛ (2pts)
🟨🟨🟨 (3pts)
🟨⬛⬛ (1pt)
🟨🟨🟨 (3pts)

Play today's: whodis-screensaver.vercel.app/daily-game
```

## DB Schema (new tables)

```sql
-- Today's 5 celebrities (seeded, generated on first request)
CREATE TABLE daily_game_challenges (
  id SERIAL PRIMARY KEY,
  date DATE UNIQUE NOT NULL,
  celebrity_ids INTEGER[] NOT NULL, -- array of 5 IDs
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Player scores (one per subscriber per day)
CREATE TABLE daily_game_scores (
  id SERIAL PRIMARY KEY,
  email TEXT NOT NULL,
  date DATE NOT NULL,
  score INTEGER NOT NULL, -- 0-15
  round_details JSONB NOT NULL, -- [{celebrity_name, points, hints_used}, ...]
  submitted_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(email, date)
);
```

## API Routes (new)

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/daily-game/challenge` | GET | Get/generate today's 5 celebrities |
| `/api/daily-game/submit` | POST | Submit score after completion |
| `/api/daily-game/leaderboard` | GET | Today's/weekly/monthly rankings |
| `/api/daily-game/send` | GET | Cron-triggered email (Vercel cron, 7AM UTC) |

## Existing Resources Reused

| Resource | Reused How |
|----------|-----------|
| `celebrities` table (632 rows) | Source pool — all photo_types, not just bw |
| R2 photos | Same CDN delivery |
| `useGameSession` hook | Identical game logic |
| Game UI components | Same playing screen |
| `lib/daily.ts` | `getDayNumber()`, `getTodayDateStr()` |
| `daily_subscribers` table | Same subscription — one list, two daily games |
| Brevo email | Same sender, second email template |
| Daily Deathmatch seeding pattern | Clone for game challenge type |

## New Pieces to Build

1. DB tables (daily_game_challenges, daily_game_scores)
2. 4 API routes (challenge, submit, leaderboard, send)
3. `/daily-game` page — play page with one-attempt lock
4. `/daily-game/leaderboard` page — daily/weekly/monthly views
5. Results screen with leaderboard position + share card
6. Email template for Daily Five notification
7. Vercel cron entry (second cron at ~7:05 AM UTC, offset from Deathmatch)
8. localStorage: lock after play, store history

## Open Questions

- Combined email (Deathmatch + Daily Five in one) vs. two separate emails?
- Expand celebrity pool beyond bw (143) to all 632? Master photos have no hints — harder mode?
- Anonymous leaderboard (email hash) or display names?
- Weekly/monthly prizes or just bragging rights?

## Origin

Concept emerged from Codex market benchmark (2026-04-18). Initial "Daily Five" idea was URL-only/Wordle-style. Refined through discussion: email subscription + leaderboard is the actual driver — shared seed without competition is meaningless at WHO DIS? scale.
