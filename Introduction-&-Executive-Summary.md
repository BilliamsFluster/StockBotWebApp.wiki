- Purpose: Train deep reinforcement learning (RL) policies on historical market data, backtest deterministically, and serve artifacts and insights via a full‑stack web app.
- Pillars: Data/Features, Environments/Config, RL Training (SB3 PPO), Backtesting, Serving APIs (FastAPI), Proxy/Auth (Node/Express), Frontend (Next.js), and Providers (Alpaca/Schwab + YFinance ingestion).
- Opinionated Design: Config‑first, reproducible runs, artifact‑centric workflows, strict separation of concerns between Python (quant/RL) and Node (auth/proxy/UI backend).

Key Entry Points
- Frontend: `frontend/src/app/stockbot/page.tsx:1`
- Node server: `backend/server.js:1`
- FastAPI app: `stockbot/server.py:1`
- Train PPO: `stockbot/rl/train_ppo.py:1`
- Backtest: `stockbot/backtest/run.py:1`