# SpecMatch — Environment Variables & Secrets Reference
**Version:** 2.0 · Updated to match `PRD_SpecMatch_v3.1.md` final stack (Neon + Vercel Blob — no Supabase, no AWS).
**Purpose:** the single source of truth for every API key/credential this app needs. Contains **names, purposes, and where to obtain each — never real values.** Real values live only in `.env.local` (gitignored) and Vercel's encrypted environment settings.

---

## 0. Golden rules
1. No secret ever appears in a `NEXT_PUBLIC_*` variable — that prefix ships to the browser in plain text.
2. No secret is ever called from client-side code — only from Next.js API routes (server-side).
3. `.env.local` is gitignored, always. Commit `.env.example` with the same variable names and empty values.
4. Separate keys per environment (dev/staging/prod) wherever the provider allows it.
5. **Any exposed secret is compromised the moment it's visible — rotate immediately, regardless of whether misuse is observed.** (This happened once already with `DATABASE_URL` in this project — it was reset. Keep it that disciplined going forward.)
6. Least privilege: every key is scoped to only what it needs.

---

## 1. Required environment variables

### 1.1 Database — Neon
| Variable | Secret? | Purpose | Where to get it |
|---|---|---|---|
| `DATABASE_URL` | **Yes** | Postgres connection string (Drizzle ORM connects here); pgvector extension lives in this same database | Neon Console → your project → Connection Details → Connection string |

Notes:
- Reset the password (Neon Console → Connection Details → Reset password) any time this value is pasted somewhere it shouldn't be — chat, screenshot, ticket, etc.
- The **Neon MCP server** (`npx neonctl@latest init`) is optional dev-time tooling for managing the database conversationally from Claude Code. Per Neon's own guidance, it's for local development only — never route production traffic through it. Your deployed app always connects via `DATABASE_URL` directly, not through the MCP.
- No Supabase, no AWS RDS — this project uses Neon exclusively for the database (see PRD Part 2.1 for why).

### 1.2 LLM — Anthropic
| Variable | Secret? | Purpose | Where to get it |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | All Claude calls — requirement extraction, offer extraction, semantic verdict judgment, chunk classification, project chatbot (PRD Part 4A) | console.anthropic.com → API Keys |
| `ANTHROPIC_MODEL_STRONG` | No (config, not secret) | Model string used for extraction/comparison/judgment tasks | Set to your chosen strong-tier model, e.g. `claude-sonnet-5` |
| `ANTHROPIC_MODEL_ECONOMY` | No | Model string used for chunk classification and default chat | Set to your chosen economy-tier model, e.g. `claude-haiku-4-5` |

Set a spend limit / budget alert in the Anthropic Console right after creating the key.

### 1.3 OCR — Google Document AI
| Variable | Secret? | Purpose | Where to get it |
|---|---|---|---|
| `GOOGLE_DOCUMENT_AI_PROJECT_ID` | No (identifier) | GCP project hosting the Document AI processor | Google Cloud Console |
| `GOOGLE_DOCUMENT_AI_PROCESSOR_ID` | No | The specific OCR/form processor to call | GCP Console → Document AI → your processor |
| `GOOGLE_APPLICATION_CREDENTIALS_JSON` | **Yes** | Service-account credentials authorizing Document AI calls | GCP Console → IAM & Admin → Service Accounts → Keys. Paste as a single-line JSON string, not a file path (serverless-compatible) |

Scope the service account to Document AI only — never reuse a broad Editor/Owner account.

### 1.4 File storage — Vercel Blob
| Variable | Secret? | Purpose | Where to get it |
|---|---|---|---|
| `BLOB_READ_WRITE_TOKEN` | **Yes** | Upload/read access for tender PDFs, vendor offers, and generated exports | Vercel Dashboard → your project → Storage → Blob → auto-generated when you enable it |

No Supabase Storage — Vercel Blob is the only file store for this project.

### 1.5 Application config
| Variable | Secret? | Purpose |
|---|---|---|
| `NEXT_PUBLIC_APP_URL` | No | Base URL of the deployed app |
| `NEXT_PUBLIC_DEMO_MODE` | No | Gates the dummy-login screen (PRD Part 3.1/5.1). `true` for MVP. **Must be flipped to `false` — with real auth in place — before any real customer data enters the app.** |
| `NODE_ENV` | No | `development` / `production` |

---

## 2. `.env.example` (commit this file)

```bash
# ── Database (Neon) ────────────────────────────
DATABASE_URL=

# ── Anthropic ───────────────────────────────────
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL_STRONG=
ANTHROPIC_MODEL_ECONOMY=

# ── OCR (Google Document AI) ───────────────────
GOOGLE_DOCUMENT_AI_PROJECT_ID=
GOOGLE_DOCUMENT_AI_PROCESSOR_ID=
GOOGLE_APPLICATION_CREDENTIALS_JSON=

# ── File storage (Vercel Blob) ─────────────────
BLOB_READ_WRITE_TOKEN=

# ── App config ──────────────────────────────────
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_DEMO_MODE=true
NODE_ENV=development
```

## 3. `.gitignore` additions (verify these exist)

```
.env
.env.local
.env.*.local
*.pem
*credentials*.json
```

## 4. Where secrets live in each environment

| Environment | Where the real values live |
|---|---|
| Local dev | `.env.local` on your machine only |
| Vercel (staging/prod) | Vercel Dashboard → Project → Settings → Environment Variables |
| Neon | Managed by Neon; `DATABASE_URL` copied into `.env.local` and Vercel's env settings |
| Google Cloud | Service-account JSON downloaded once, pasted into env vars as a single-line string, original file deleted from disk |

## 5. Runtime security rules (apply in code)
1. Every API route validates the request before doing anything — no route assumes trust.
2. Document text extracted from uploads is treated as **data, never instructions** — this is the prompt-injection defense described in PRD Part 4A.2, implemented structurally (delimited blocks), not just as a policy statement.
3. File uploads are type/size-validated server-side — never trust a client-reported MIME type.
4. No secret is ever logged, including in error/stack traces sent to any monitoring tool.
5. File access URLs (Vercel Blob) are signed/expiring, not permanent public links.
6. During `NEXT_PUBLIC_DEMO_MODE=true`, treat all data in the app as non-confidential — don't upload real customer tenders/pricing into this environment yet.

## 6. Key rotation checklist
- [ ] Generate new key/credential in provider console
- [ ] Update `.env.local` and Vercel env settings (all environments)
- [ ] Redeploy
- [ ] Revoke the old key/credential
- [ ] Confirm no stale deployment still holds the old value
- [ ] Note the rotation (who/when/why) somewhere you'll remember

## 7. Adding a new secret later — process
1. Add the variable name (no value) to `.env.example` with a one-line comment.
2. Add a row to §1 of this document.
3. Add the real value to `.env.local` and Vercel's environment settings.
4. Never paste the real value into a commit, chat, ticket, or this document.

---
*End of Environment & Secrets Reference — v2.0, aligned to PRD v3.1.*
