# Sentinel — AI Guardrail & Real-Time Content Arbitration

A small FastAPI application that screens prompts, generates a draft, reviews it in a second pass, and only releases an approved answer. Local development uses Ollama; the hosted Render profile uses Groq's `openai/gpt-oss-20b`. It includes sign-up/sign-in, private document upload/download, profile pictures, and interactive API docs at `/docs`.

## Run locally

Requires Python 3.13 and [Ollama for Windows](https://ollama.com/download/windows). Local `.env.example` defaults to Ollama, so no API key is needed locally. Ollama's documentation lists the RTX 2060 as supported; see its [Windows notes](https://github.com/ollama/ollama/blob/main/docs/windows.mdx) and [GPU support list](https://github.com/ollama/ollama/blob/main/docs/gpu.mdx).

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
ollama pull qwen2.5:3b-instruct-q4_K_M
ollama create sentinel-local -f Modelfile
uvicorn app.main:app --reload --env-file .env
```

The included `Modelfile` caps context at 4,096 tokens and output at 768 tokens. Local arbitration is serialized to limit VRAM use. The exact quantized tag is listed in the [Ollama model library](https://ollama.com/library/qwen2.5/tags); Ollama's [OpenAI-compatible API](https://github.com/ollama/ollama/blob/main/docs/api/openai-compatibility.mdx) is used at `http://127.0.0.1:11434/v1`.

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) and create an account. Interactive API docs are at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs). In development, data is created in `./data`. To use HTTPS locally or in production, set `COOKIE_SECURE=true`.

The blank example `APP_SECRET` makes the app generate a temporary development secret at startup. Set a persistent random value there if you want the hashed rate-limit buckets to remain stable across restarts.

## Configure the two model calls

The local `.env` uses Ollama. The Render blueprint selects Groq GPT-OSS 20B for the hosted app. Set these values in the Render environment settings (or another hosted server environment):

```text
LLM_PROVIDER=groq
GROQ_API_KEY=your-server-side-key
GROQ_MODEL=openai/gpt-oss-20b
GROQ_REVIEW_MODEL=openai/gpt-oss-20b
```

The hosted app uses Groq's OpenAI-compatible endpoint `https://api.groq.com/openai/v1`, so no extra Python package is needed. Create a key in the [Groq console](https://console.groq.com/keys). Keep it in the host's secret settings; do not put it in browser code or commit it to GitHub. The `openai/gpt-oss-20b` model is listed as an active Groq model and supports reasoning and JSON object mode. Check Groq's [model list](https://console.groq.com/docs/models), [model details](https://console.groq.com/docs/model/openai/gpt-oss-20b), and current account billing/limits before use.

The same model is used for generation and review by default; the second call is a check, not an independent model, and cannot guarantee truth. The Groq reviewer uses low reasoning effort and a larger token budget to reduce truncated JSON verdicts. For a separately configured reviewer, set `GROQ_REVIEW_MODEL` to another compatible model. This app does not use web search or retrieve uploaded documents, so answers may be wrong about facts requiring current sources. If the provider is unavailable or settings are incomplete, the app fails closed with `I dont know` and the cold-start disclaimer. Server logs include provider, stage, error type, HTTP status, sanitized upstream error code/type, and provider request ID when available; prompts and credentials are not logged. Local HTTP is allowed only for loopback hosts; remote model endpoints must use HTTPS.

For local use, keep `LLM_PROVIDER=ollama` and the local Ollama settings in `.env`. The Render blueprint uses Groq; add `GROQ_API_KEY` as a secret in the Render dashboard after deployment. Do not set the Groq key on your local machine unless you intentionally want local app code to call the hosted API.

Optional brand blocking is configured on the server, as a comma-separated list:

```text
BLOCKED_BRANDS=Example Rival,Another Product
```

The built-in structural checks catch common prompt override and hidden-instruction requests. Tune `app/guardrails.py` and `BLOCKED_BRANDS` for the intended brand and policy; the defaults intentionally do not assume which company owns the deployment.

## Run and deploy

The included `render.yaml` describes a Python 3.13 web service with a free plan. This app intentionally uses SQLite; it does not require Supabase settings. Set `APP_ALLOWED_HOSTS` to the deployment hostname if the host does not provide `RENDER_EXTERNAL_HOSTNAME` automatically. Add `GROQ_API_KEY` as a secret in the Render dashboard. The app creates its SQLite database and upload directory under `DATA_DIR` (default `./data`). Free hosts may restart or replace local storage, so SQLite records and uploaded files may not survive restarts or deploys.

For another ASGI host, run:

```bash
uvicorn app.main:app --host 0.0.0.0 --port "$PORT"
```

Set these production values before exposing the app:

```text
ENVIRONMENT=production
APP_SECRET=<at least 32 random characters>
COOKIE_SECURE=true
APP_ALLOWED_HOSTS=<your exact hostname>
```

Registration is open by default for the demo. Set `ALLOW_REGISTRATION=false` after initial account creation if self-service signup is not wanted.

## How it works

1. `PromptGateMiddleware` inspects `/api/chat` requests before route handling. It blocks common prompt injection patterns and configured brand names. A blocked prompt gets the standard fail-closed answer.
2. `/api/chat` requires an authenticated session and CSRF token, then applies per-account request limits.
3. `app/llm.py` sends a draft request to the generation model and a second review request to the configured review model. The reviewer returns a JSON approval verdict; after approval, the app releases the original draft only if its deterministic structural checks pass.
4. Missing settings, provider errors, timeouts, malformed review responses, or rejected drafts return `I dont know` with: “This service uses free-tier facilities, so cold starts can take some time.” Local inference gets a longer timeout for cold model loading. Provider failures are recorded in server logs without prompt text or credentials.
5. The browser chat requests `/api/chat?stream=true` and displays live server-sent progress for screening, generation, review, and release. The API keeps its regular JSON response by default for `/docs` and other clients. `/docs` is FastAPI's interactive OpenAPI page; the browser interface is dark and responsive.

## Security and file behavior

- Passwords use Argon2id; login and registration have persistent rate limits. Sessions use random opaque tokens stored only as SHA-256 hashes, `HttpOnly`, `SameSite=Strict` cookies, 12-hour expiry, and CSRF checks on authenticated writes.
- Host validation, same-origin checks, body-size limits, restrictive response headers, no-store API responses, SQLite parameter binding, and per-user document authorization are enabled.
- Document uploads accept arbitrary file types, are stored under random server-generated names, and download as attachments with `nosniff`. Names are retained only as display/download metadata. Each file is limited to 25 MB and each account to 100 MB. Files are not parsed, previewed, or added to model prompts.
- Profile pictures accept PNG, JPEG, WebP, or GIF up to 2 MB. The first frame is resized and re-encoded as PNG before storage.
- For enterprise use, add malware scanning, durable storage, backups, audit retention, stronger account recovery, and organization-specific policies. This demo does not scan files for malware or verify model claims. Configure your model provider's retention and privacy controls before sending prompts.

## Project map

```text
app/
  config.py       Environment configuration
  database.py     SQLite schema and connection management
  guardrails.py   Prompt and answer structure checks
  llm.py          Dual-model generation and review
  main.py         FastAPI routes, middleware, sessions, and file handling
  static/         Cyberpunk dark-mode web interface
requirements.txt  Python dependencies
Modelfile         Local Q4 quantization profile and context limits
render.yaml       Render deployment blueprint
```

The local 3B model has less capability than the hosted model, and using one model for both passes makes review less independent. Structural prompt checks still run before generation, and output checks still run after review. For stronger review, configure a separate reviewer model.
