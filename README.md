# World Cup Predictions Telegram Bot

Predicts FIFA World Cup match outcomes by combining **FIFA ranking points** and **live bookmaker odds**, then posts predictions on command or automatically before kickoff.

⚠️ **Honesty note:** no model can guarantee accurate football predictions. This combines two solid signals (rankings + market odds) into a probability estimate — it will not always be right.

## Setup

```bash
npm install
cp .env.example .env
```

Fill in `.env`:
- `TELEGRAM_BOT_TOKEN` — create a bot via [@BotFather](https://t.me/BotFather), copy the token it gives you.
- `BROADCAST_CHAT_ID` — chat/group/channel ID to auto-post predictions to. Leave blank to disable auto-posting (the `/predict` command still works without it). Add your bot to the group/channel as admin first.
- `ODDS_API_KEY` — free key from [the-odds-api.com](https://the-odds-api.com) (500 free requests/month). Leave blank to use rankings-only predictions.
- `HOURS_BEFORE_KICKOFF` — how far ahead of kickoff to auto-post (default 24).

Run it:
```bash
npm start
```

## Commands

- `/predict TeamA vs TeamB` — instant prediction, e.g. `/predict Argentina vs Brazil`
- `/rankings` — lists all teams currently loaded with their FIFA points
- `/help` — usage reminder

## Data you need to maintain

- **`src/data/fifaRankings.json`** — update with current FIFA ranking points before the tournament from [inside.fifa.com](https://inside.fifa.com/fifa-world-ranking). Team names here must exactly match what you use in `/predict` and in fixtures.
- **`src/data/fixtures.json`** — replace the sample entry with the real match schedule once published. Each entry needs `id`, `home`, `away`, `kickoff` (ISO 8601 with timezone), `stage`. The scheduler checks this file every 30 minutes and auto-posts predictions for matches starting within the configured window, then marks them `posted: true` so they don't repeat.

## How predictions are calculated

1. **Ranking-based estimate**: FIFA points are converted to a win probability using a logistic curve (like Elo), plus a small home-advantage bump and a draw probability that widens when teams are closely matched.
2. **Odds-based estimate**: live bookmaker odds (decimal, h2h market) are pulled from the-odds-api, averaged across bookmakers, and converted to implied probabilities with the bookmaker margin removed.
3. **Combined**: when odds are available, the final probability is a weighted blend (65% odds / 35% rankings, since markets price in form, injuries, and other live information rankings miss). If no odds are found for a match, it falls back to rankings-only.

## Notes & limits

- The odds API's World Cup sport key may only populate close to and during the tournament — until then, predictions will use rankings only, which is expected.
- `the-odds-api` free tier is rate-limited; the bot fetches odds once per scheduler run (every 30 min) and reuses it for all matches in that batch.
- This is for entertainment/informational use — please don't use it as financial betting advice; the bot includes a disclaimer in every prediction message.
