# Krikbuzz Live
Needs Node 22.13+.

    npm install
    ADMIN_EMAIL=admin@example.com ADMIN_PASSWORD=change-me-now SECRET=long-random-string npm start

Open http://localhost:3000

LLM (any OpenAI-compatible provider): set LLM_URL (full chat/completions URL), LLM_KEY, LLM_MODEL.
Without them: template commentary, keyword-based Ask, word-list moderation. M6 needs them.

- Storage: SQLite file (DB env var). Keep it on a persistent disk when deploying.
- Simulator: one ball per 2.5 s, T20 innings, loops forever.
- Admin: POST /api/matches/demo/simulate {"balls":6} bowls extra balls.
- "over" is 1-based. Only the next over is open for predictions.
- Single instance. Not included: Redis scale-out, innings summary, push, offline PWA, voice.
