# AGENTS.md

## Cursor Cloud specific instructions

This repo is **ChatGPT-Next-Web**, a single Next.js 13 application (no backend service other than the Next.js API routes under `app/api`). Node 22 + Yarn 1 (classic) are used; the lockfile is `yarn.lock`.

### Run / lint / build / test
Standard scripts live in `package.json`:
- Dev server: `yarn dev` (serves on `http://0.0.0.0:3000`).
- Lint: `yarn lint`.
- Production build: `yarn build` (uses `BUILD_MODE=standalone`).
- There is no automated test suite in this repo.

### Non-obvious caveats
- The dev server logs several `Watchpack Error ... EACCES: permission denied, watch '/etc/credstore'` (and similar for `/root/.ssh`, `/run/sudo`) lines on startup. These are harmless — Next.js tries to watch some root-owned system paths and is denied. The server still compiles and serves normally.
- No environment variables are required just to run the UI. `OPENAI_API_KEY` in a `.env.local` (see `.env.template`) is only needed for the server to proxy requests to OpenAI; otherwise users paste their own API key in the app's Settings. Setting `CODE=...` in `.env.local` gates the app behind an access password, so leave it unset for local dev unless you want to test that flow.
- The app is client-heavy: the chat UI, mask/prompt store, and settings are all fully usable without any API key. Sending a message renders the user bubble immediately and then shows "Typing…" while awaiting an LLM response (which only completes if a valid API key/base URL is configured).
