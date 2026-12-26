# Local setup notes

Quick notes for my own deployment.

- Backend is a FastAPI app: `cd backend && uvicorn app.main:app --reload --port 8000`
- Frontend is Next.js on port 3000 (expects the backend at :8000).
- LLM calls go through the self-hosted FastAPI relay (OpenAI-compatible):
  `OPENAI_BASE_URL=http://178.105.211.179:8080/v1` with `OPENAI_MODEL=deepseek-chat`.
- Credentials live in `.env` (`OPENAI_API_KEY`), copied from `.env.example`.
- Pin `LLM_MODE=openai` so it doesn't fall back to the extractive mode.
