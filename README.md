# WhatsApp Bulk Sender (Compliant)

Backend: Node/Express + BullMQ + WhatsApp Cloud API
Frontend: Vite React UI
Infra: Redis via Docker Compose

## Prereqs
- Docker (for Redis)
- Node.js 18+ (install via nvm) — for backend and frontend
- WhatsApp Cloud API credentials

## Setup

### Easiest: one command dev

```bash
cd ~/whatsapp-bulk
npm run dev
```

This will:
- Start Redis via Docker
- Ensure backend/.env exists (copied from .env.example if missing)
- Start backend on :3000 and frontend on :5173

### Manual setup (if you prefer)

1) Start Redis
```bash
cd ~/whatsapp-bulk
docker compose up -d
```
2) Backend
```bash
cd ~/whatsapp-bulk/backend
cp .env.example .env
# Fill WhatsApp Cloud API vars
npm install
npm run dev
```
3) Frontend
```bash
cd ~/whatsapp-bulk/frontend
npm install
# Ensure VITE_BACKEND_URL in .env points to http://localhost:3000
npm run dev
```

Here’s the fastest way to get it running, plus a quick diagnose if it doesn’t.

Run everything (one command):
```bash
cd ~/whatsapp-bulk
npm run dev
```
- UI: http://localhost:5173
- API: http://localhost:3000

If that doesn’t come up, run this quick diagnose (copy-paste as one block):
```bash
# 1) Redis up?
cd ~/whatsapp-bulk
docker compose up -d
docker ps | grep redis

# 2) Backend env present?
[ -f backend/.env ] || cp backend/.env.example backend/.env
sed -n '1,20p' backend/.env

# 3) Install deps and start backend
cd ~/whatsapp-bulk/backend
npm install
npm run dev
```
Open a second terminal for the UI:
```bash
cd ~/whatsapp-bulk/frontend
npm install
npm run dev
```

If you still see errors:
- Share the exact error lines from the backend terminal.
- Confirm you’ve filled real values in `~/whatsapp-bulk/backend/.env` for:
  - `WHATSAPP_TOKEN`
  - `WHATSAPP_PHONE_NUMBER_ID`
  - `WABA_ID`
  - `WEBHOOK_VERIFY_TOKEN`

Common fixes:
- Port in use: change `PORT` in `backend/.env` (e.g., 3001) and re-run.
- Docker not found: install Docker Desktop, then `docker compose up -d` again.
- Missing Node: run `nvm use --lts` in each terminal.
