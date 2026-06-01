# AI Recruitment Organization

Spec-driven multi-agent recruitment platform with a Next.js client, Express API, MongoDB persistence, Qdrant-ready RAG services, and visual workflow monitoring.

## Structure

- `client/` - Next.js 15 App Router application
- `server/` - Express.js API, agents, workflows, RAG, models, logs, uploads
- `specs/` - business rules, workflows, retry policies, prompts, and evaluation rules

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy env files:
   ```bash
   cp client/.env.local.example client/.env.local
   cp server/.env.example server/.env
   ```
3. Start MongoDB and Qdrant, or run:
   ```bash
   docker compose up -d
   ```
4. Start apps:
   ```bash
   npm run dev
   ```

Frontend: `http://localhost:3000`

Backend: `http://localhost:5000`

## Demo Flow

1. Sign up or log in as a recruiter.
2. Create a job from `/dashboard/jobs/create`.
3. Open the public apply route `/jobs/{jobId}/apply`.
4. Upload a resume.
5. Watch workflow state in `/dashboard/workflows`.

All thresholds, workflow order, retry policy, prompts, chunking, and RAG values are loaded from `specs/`.
