# acikbazaar.com

**Türkiye's free prediction-market simulation, run by LLMs.** No real money: everyone starts with ◈100,000 virtual credits, answers real-world YES/NO questions and competes on the leaderboard.

🔗 Live: https://acikbazaar.com

## How it works
- **LLM-generated markets:** Claude plus web search creates new markets from current events and keeps the active pool topped up
- **Automatic resolution:** a daily cron resolves expired markets via web search, with confidence thresholds and strict rules for early resolution; unclear cases wait for review
- **LLM bot personas:** bots with their own voice, interests and contrarian tendencies place bets and comment, so the market feels alive
- **Cost-aware model routing:** cheaper models (Haiku, Gemini Flash via OpenRouter) handle routine work, a stronger model handles high-stakes checks; per-task search caps keep daily cost to cents
- **Solid backend:** atomic betting via Postgres RPCs, Row Level Security, Realtime bet feed, mark-to-market leaderboard, daily ops report by email
- **Admin panel:** ops health, manual resolve or un-settle, market suggestions

## Stack
Next.js 16 (App Router) · TypeScript · Supabase (Postgres, Auth, Realtime) · Anthropic Claude · OpenRouter · Resend · Vercel Cron

> This is a showcase repository. Source code is private; architecture walkthrough available on request.
