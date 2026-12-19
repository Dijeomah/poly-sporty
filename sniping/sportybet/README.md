# SportyBet Module

A Telegram-driven SportyBet betting-tip assistant, built as a sub-project
inside the larger `sniping/` bot. It pulls high-confidence picks directly
from SportyBet's own live odds, curates single picks or accumulators, has
Claude review them for extra analytical edge, and generates a SportyBet
booking code you tap to confirm and place the actual stake yourself.

This module does **not** run standalone — it's imported by `../bot.py`,
the shared Telegram entrypoint for this whole repo (Solana sniper + BTC arb
+ SportyBet all live in one bot process). To run everything:

```bash
cd ..              # sniping/
python3 bot.py
```

## Layout

| File | Purpose |
|---|---|
| `sporty.py` | Prediction engine, SportyBet API client, per-user orchestrator (`SportyBot`), `SportyBotManager` |
| `sporty_database.py` | SQLite persistence — rollovers, pick history, daily generation limits (`sporty.db`, gitignored) |
| `claude_analyst.py` | Shells out to the `claude` CLI to rank curated picks by analytical confidence |
| `sportybet-agent.md` | System prompt for the Claude analysis pass — the "SportyBet Analyst" persona |
| `sporty_discover.py` | One-off manual tool: opens a browser, logs in with `.env` credentials, and dumps SportyBet's API shapes to `sporty_api_map.json`. Reference/debugging only — not used by the bot itself. |
| `sessions/` | One session-cookie file per Telegram user (`<user_id>.json`), gitignored |

## Multi-user model

Every `cmd_sporty_*` Telegram command is intentionally **not** owner-only —
unlike the Solana sniper / BTC-arb commands in `bot.py`, anyone who messages
the bot can use SportyBet features. `SportyBotManager` (in `sporty.py`)
lazily creates one isolated `SportyBot` per Telegram user id the first time
they interact — separate active rollover,
separate pick history, separate daily generation count. Odds/prediction
data (`PredictionEngine`) is shared across everyone since it isn't
user-specific.

### No SportyBet login needed

SportyBet creates booking codes without an account, so nobody has to connect
one: users generate a code here, then load it in their own SportyBet app.
`/sporty_login` is owner-only and optional. If an anonymous booking fails, the
bot retries with the owner's saved session on the owner's own tickets.

### When SportyBet refuses the server

SportyBet can answer automated traffic with a `202 challenge`, as it does for
some hosting providers. The bot doesn't try to get around that. It builds the
ticket from The Odds API instead (match winners only, at most 15 games) and
marks it as having no booking code, so people add the games themselves. It tries
SportyBet again on later requests, at most once every 10 minutes.

## What it actually does

- `/sporty_pick [odds] [days]` — one single-game pick near the target odds.
  Capped at **5 per user per day**, vetoed picks included
- `/sporty_acca [target] [days]` — an accumulator sourced **directly from
  SportyBet's own live event list** (not The Odds API), so every leg is
  already confirmed to exist and be bookable. Picks the safest verified
  market per game — 1X2/Winner, Over/Under (all lines, plus Home/Away/Corners
  variants), Handicap, GG/NG, Double Chance, and the early-settlement
  markets 1UP/2UP/Never Down/Double Chance-1UP — the only market shapes
  whose booking payload has been verified against real SportyBet responses.
  Excludes SportyBet's "Simulated Reality League" (virtual/simulated
  fixtures). Capped at **5 generations per user per day**; each regenerate
  excludes games already used in a ticket booked earlier that day, so you
  get genuinely different games/selections.
- `/sporty_rollover [odds] [days]` — same SportyBet-sourced accumulator
  logic as `/sporty_acca`, run once per day for N days (a same-day
  mini-accumulator when the target odds need multiple legs — a single real
  match usually can't reach an arbitrary target on its own). Each day's
  ticket is restricted to games kicking off within that day (`days_ahead=1`)
  so it never mixes in games from later days just to hit the target odds.
  The next day's ticket is scheduled for right after the current day's last
  game actually finishes (latest leg's kickoff + a 3h buffer for match
  length/stoppage/settlement), not a blind 24h timer. Persisted so a
  bot restart resumes it instead of losing the plan
- `/sporty_today` — every booking code generated today (Nigerian time) by any
  user, without showing who made it
- `/sporty_history` — win/loss track record once picks have kicked off and
  been settled against real results
- Claude analysis (via `claude_analyst.py` + `sportybet-agent.md`) reviews
  the top curated candidates each time an accumulator is built and
  re-ranks them by analytical confidence — this shells out to the `claude`
  CLI in non-interactive mode, so it runs through your existing Claude Code
  session/subscription rather than needing a separate `ANTHROPIC_API_KEY`.
  If the `claude` CLI isn't on `PATH`, or its output can't be parsed, this
  step is silently skipped and the pure odds-based ranking is used instead.

## What it deliberately does not do

- **No real-money auto-staking.** SportyBet's API only exposes a
  booking-code endpoint (`/orders/share`) — there is no discovered
  endpoint to place an actual wager. You still tap to confirm the stake
  yourself on SportyBet.
- **No untested markets.** `SportyBetBooker._SAFE_MARKET_NAMES` in
  `sporty.py` lists every market whose booking payload shape (including the
  `specifier` field some markets require) has been verified against real
  SportyBet responses — currently 1X2/Winner, Over/Under (all lines +
  Home/Away/Corners variants), Handicap, GG/NG, Double Chance, and
  1UP/2UP/Never Down/Double Chance-1UP. **Asian Handicap, Correct Score,
  minute-interval markets, and combo markets (e.g. "1X2 & GG/NG") don't
  appear at all** in the event-listing API this module reads from — verified
  by scanning 500 live events across the richest available matches, only 16
  distinct market names ever showed up. Getting those would need discovering
  a different SportyBet endpoint (the full match-detail page, not the bulk
  listing), not just a code change. Betting real money into a guessed
  payload shape is exactly the kind of mistake this module is built to avoid.
- **Corners and 1UP/2UP/Never Down/Double Chance-1UP are bookable but not
  auto-settled.** Corners needs a corner-count stats source we don't fetch;
  the early-settlement markets need the goal-by-goal timeline (did a team
  ever lead by N goals), not the final score. Both are left `pending`
  forever in `/sporty_history` rather than risk grading them wrong.
