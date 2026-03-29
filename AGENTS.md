# AGENTS.md

## Cursor Cloud specific instructions

### Architecture

CINEA is a two-service application:
- **Next.js** (frontend + API routes) on port 3000
- **Python FastAPI** (video processing engine) on port 8000
- **MongoDB** for data persistence

See `README.md` for standard dev commands (`npm run dev`, `npm run dev:all`, etc.).

### Starting services

1. **MongoDB**: `mongod --dbpath /data/db --logpath /tmp/mongod.log --bind_ip_all --fork`
2. **Python API**: `cd python-api && python3 -m uvicorn main:app --reload --host 0.0.0.0 --port 8000 &`
3. **Next.js**: `cd /workspace && npx next dev --port 3000`

The `api:python` npm script in `package.json` uses a Windows-style path (`venv\\Scripts\\python.exe`); on Linux, run uvicorn directly as shown above.

### Environment variables

Create `.env.local` in the repo root and `.env` in `python-api/`. Both need at minimum:
- `MONGODB_URI=mongodb://localhost:27017/cinea`
- `OPENAI_API_KEY` (placeholder OK for startup; real key needed for AI features)
- `PYTHON_API_URL=http://localhost:8000` (in `.env.local`)

### Lint

`npm run lint` runs ESLint. Pre-existing warnings/errors exist in the codebase (not zero-warning clean).

### Build

`npm run build` (or `npx next build`) compiles the Next.js app.

### Health check

`curl http://localhost:3000/api/health` returns `{"python":{"status":"ok"},"ffmpeg":{"status":"ok"},"ready":true}` when both services are running.

### Gotchas

- The Python `requirements.txt` specifies `numpy>=1.26.0,<2.0` and `moviepy==1.0.3`. MoviePy 1.x uses the removed `PIL.Image.ANTIALIAS`; `main.py` patches this at startup.
- `imageio-ffmpeg` bundles its own FFmpeg binary, but the system `ffmpeg` package is also installed and works fine.
- The `concurrently`-based `npm run dev:all` script references a Windows venv path and won't work on Linux; start services separately instead.
