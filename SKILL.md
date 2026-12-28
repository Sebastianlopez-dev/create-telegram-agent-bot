---
name: create-telegram-agent-bot
description: Scaffold a TypeScript Telegram bot that reads Google Drive files and answers questions with Groq or OpenRouter, stores conversations in Firebase, and deploys to Hugging Face Spaces with optional GitHub Actions CI/CD and uptime checks. Use when the user asks to create, scaffold or bootstrap a Telegram bot or agent with Google Drive access, or to rebuild an existing Telegram bot on this stack, even if phrased casually. Generates the project structure, starter code, an .env template with direct links to each API console, deployment guides and a security checklist.
compatibility: Requires Claude Code with git and Node.js 22 or newer. Engram memory is optional. Context7 and Superpowers are recommended companion skills; they are not bundled.
---

# Create Telegram Agent Bot — Skill

## Overview

This skill scaffolds the **starting code** for a Telegram agent that:
- Reads Google Drive files shared with its service account (two access modes)
- Answers with free-tier AI models (Groq, OpenRouter, or Groq with OpenRouter fallback)
- Persists messages in Firebase Firestore
- Deploys to Hugging Face Spaces, optionally through GitHub Actions CI/CD
- Includes uptime monitoring and short, checklist-style docs

The output is a scaffold, not a finished product: API calls are stubs the user
completes and tests with real credentials.

**Output:** Complete project structure in `<project-name>/` with:
- `agents/` — Core agent logic (brain of the project)
- `AGENTS.md` — Links to `agents/` documentation
- `CLOUD.md` — Deployment & environment setup
- `PROJECT_STATUS.md` — Live status synced with Engram
- `docs/` — Deployment guides (token-optimized)
- `skills/` — Pointers to Context7 and Superpowers plus the project's own skill
- `.env.template` — API setup with direct links
- Dockerfile + GitHub Actions CI/CD
- `src/` — Starter code (telegram handler, drive service, firebase persistence)

---

## Phase 1: Capture Intent

When invoked with project name, clarify:

1. **Project Name**: `{name}` → creates `{name}/` folder
2. **AI Models**: Which to use?
   - `groq` (Groq API, free tier, very fast)
   - `openrouter` (OpenRouter, many models including free ones)
   - `both` (fallback chain: Groq → OpenRouter)
3. **Google Drive Access Mode**:
   - `link-based`: User sends a folder link → bot reads that folder only
   - `search-based`: Bot searches by folder name among the folders shared with it
   - In both modes the folder must be shared with the service account email;
     a service account cannot see a user's private Drive otherwise
   - `both`: Support both modes
4. **Deployment Target** (choose one):
   - `huggingface-only`: Simplest (HF Spaces only)
   - `github-huggingface`: Professional (GitHub + HF + auto CI/CD)
5. **Uptime Monitoring** (present both options):
   - `uptime-robot`: External service (UptimeRobot), HTTP check every 5 min on the free plan
   - `github-actions`: Scheduled workflow (if GitHub chosen); less reliable,
     and it consumes Actions minutes in private repos

---

## Phase 2: Consult Engram

**Before scaffolding:**

1. **Search for existing APIs:**
   ```
   mem_search(query: "telegram groq openrouter firebase google drive api", project: "{project-name}")
   ```
   - If found → extract API keys location
   - If not found → create `docs/API_SETUP.md` with full instructions

2. **Search for prior decisions:**
   ```
   mem_search(query: "architecture decision", project: "{project-name}")
   ```
   - If a planning workflow is active (for example ODD) → note it in `PROJECT_STATUS.md`
   - If decisions exist → reference them

3. **Check for existing best practices:**
   ```
   mem_search(query: "best practices", project: "{project-name}")
   ```

**Do not save yet.** Record the scaffold once, in Phase 10, after the files
exist. If a `{project-name}/scaffold` memory already exists, update it
instead of creating a second one.

---

## Phase 3: Best Practices Review

**Generate Security Checklist** (to be displayed to user):

```markdown
## Security & Best Practices — CRITICAL

⛔ SECRETS PROTECTION:
 ✓ .env + service-account.json MUST be in .gitignore
 ✓ NEVER commit real API keys or User IDs
 ✓ .env.example shows structure (no real values)
 ✓ Local: use .env; CI/CD: use GitHub Secrets / HF Secrets

⛔ LOGGING SAFETY:
 ✓ NO logging of: TELEGRAM_BOT_TOKEN, API_KEY, user IDs, email
 ✓ NO logging of API responses that contain secrets
 ✓ Terminal output should be safe if leaked
 ✓ GitHub Actions logs are public → use masking

⛔ VALIDATION:
 ✓ Google: Use a service account key file (never hardcode tokens)
 ✓ Telegram: Reject users outside the ALLOWED_USER_IDS whitelist
 ✓ Webhook: Set setWebhook secret_token and reject requests whose
   X-Telegram-Bot-Api-Secret-Token header does not match
 ✓ User IDs: Only store numeric ID, never username
 ✓ Rate Limiting: Respect Telegram API limits

⛔ DEPLOYMENT:
 ✓ Firebase Rules: Default deny; whitelist specific users
 ✓ Google Drive: Use a service account with read-only scope
   (drive.readonly); share only the folders the bot needs
 ✓ GitHub: Store keys as repository secrets, never in workflow files
 ✓ HF Space: Store keys as Space secrets, not public variables

See: docs/BEST_PRACTICES.md (70 lines max) for implementation
```

**Reference existing project** (e.g., Sofocles):
- Copy patterns from `src/` if user provides reference project
- Extract `.env.template` keys used in reference
- Note: "Follow patterns from Sofocles for config, error handling, logging"

---

## Phase 4: Generate Project Structure

**Create folder tree:**

```
{project-name}/
├── agents/
│   ├── README.md                    (Overview of agents in this project)
│   ├── telegram-drive-bot.md        (Agent specification)
│   ├── drive-access-modes.md        (Link-based vs search-based)
│   └── api-integration.md           (How each API is used)
│
├── AGENTS.md                        (→ "See agents/ folder for details")
├── CLOUD.md                         (→ Refs AGENTS.md for logic)
├── PROJECT_STATUS.md                (Live status from Engram)
│
├── .env.template                    (API keys with links)
├── .env.example                     (Redacted version)
├── .gitignore                       (CRITICAL: .env, service-account.json, etc)
│
├── docs/
│   ├── DEPLOYMENT.md                (Token-optimized, step-by-step)
│   ├── API_SETUP.md                 (Where to get each API key)
│   ├── BEST_PRACTICES.md            (Security, logging, patterns)
│   ├── UPTIME_SETUP.md              (Monitoring guide)
│   └── skills/
│       ├── README.md
│       ├── context7.md              (How to use Context7 for library docs)
│       └── superpowers.md           (How to use Superpowers workflows)
│
├── commands/
│   ├── README.md                    (List of all commands)
│   ├── setup.sh                     (npm install, env validation)
│   ├── dev.sh                       (npm run dev with .env check)
│   ├── build.sh                     (npm run build)
│   ├── deploy-hf.sh                 (Deploy to HF Spaces)
│   ├── deploy-github.sh             (Push to GitHub + trigger Actions)
│   ├── test-local.sh                (Local webhook test)
│   ├── logs.sh                      (Fetch logs from HF or GitHub)
│   └── cleanup.sh                   (Remove .env, node_modules, dist)
│
├── skills/
│   ├── README.md                    (Skill registry)
│   ├── context7/
│   │   └── README.md                (Install link + example queries; not a copy)
│   │
│   ├── superpowers/
│   │   └── README.md                (Install link + when to use; not a copy)
│   │
│   └── telegram-drive/
│       ├── SKILL.md                 (This project's custom skill)
│       └── references/
│           └── api-patterns.md
│
├── src/
│   ├── index.ts                     (Entry point)
│   ├── config/
│   │   └── env.ts                   (Env validation, NO logging of values)
│   ├── agent/
│   │   ├── core.ts                  (Agent logic stub)
│   │   └── tools.ts                 (Available tools)
│   ├── telegram/
│   │   ├── handler.ts               (Webhook handler)
│   │   └── middleware.ts            (Auth, validation)
│   ├── drive/
│   │   ├── service.ts               (Google Drive client)
│   │   └── modes.ts                 (Link-based vs search)
│   └── firebase/
│       ├── client.ts                (Firebase init, redact credentials in logs)
│       ├── persistence.ts           (Message storage)
│       └── queries.ts               (Retrieval)
│
├── .github/
│   └── workflows/
│       ├── deploy.yml               (Push → build → deploy to HF)
│       └── uptime-check.yml         (If GitHub Actions monitoring)
│
├── package.json
├── tsconfig.json
├── Dockerfile
├── .dockerignore
├── README.md
└── .env                             (User fills this in - NEVER commit)
```

**CRITICAL FILES FOR SECURITY:**

**`.gitignore` (must include):**
```
.env
.env.local
.env.*.local
service-account.json
.DS_Store
node_modules/
dist/
*.db
*.db-shm
*.db-wal
.atl/
```

Do not copy third-party skills (Context7, Superpowers) into `skills/`.
Write a short README with the official install link instead, so the
project never ships a stale or modified copy.

**`commands/README.md` (Max 70 lines):**

Quick-start guide showing all available commands.
```
Available commands (run from project root):
./commands/setup.sh        # Install deps, validate .env
./commands/dev.sh          # Start dev server
./commands/build.sh        # Build project
./commands/test-local.sh   # Test webhook locally
./commands/deploy-hf.sh    # Deploy to Hugging Face
./commands/deploy-github.sh # Push to GitHub
./commands/logs.sh         # View deployment logs
./commands/cleanup.sh      # Clean .env, node_modules

Each script is standalone and safe to run.
```

---

## Phase 5: Generate `.env.template` with API Links

**Create `.env.template` file (NEVER commit real values):**

**CRITICAL: All values must be placeholders only.**
**This file is committed to git — use .env for real secrets.**

```env
# ==========================================
# TELEGRAM BOT (Keep PRIVATE!)
# ==========================================
# NEVER share bot token publicly
# Get from: https://t.me/BotFather (/start → /newbot)
TELEGRAM_BOT_TOKEN="paste-your-bot-token-here"

# Your numeric user ID (https://t.me/userinfobot)
# Format: 123456789,987654321 (numbers only, comma-separated, no @)
TELEGRAM_ALLOWED_USER_IDS="your-numeric-id-only"

# Random string Telegram sends back in X-Telegram-Bot-Api-Secret-Token
# Generate one with: openssl rand -hex 32
TELEGRAM_WEBHOOK_SECRET="generate-a-random-string"

# ==========================================
# AI MODELS (FREE TIER)
# ==========================================

# OPTION A: Groq (Recommended for speed)
# Get free API key: https://console.groq.com/
# Sign up → create API key → copy here
GROQ_API_KEY="your-groq-key-here"
# Production models: https://console.groq.com/docs/models
# (Llama models moved to enterprise plans in 2026)
GROQ_MODEL="openai/gpt-oss-120b"

# OPTION B: OpenRouter (Multiple models)
# Get free API key: https://openrouter.ai/
# Sign up → API Keys → copy here
OPENROUTER_API_KEY="your-openrouter-key-here"
# openrouter/free routes each request to an available free model
OPENROUTER_MODEL="openrouter/free"

# Which to use? (groq | openrouter | both)
AI_PROVIDER="groq"

# ==========================================
# GOOGLE DRIVE
# ==========================================
# Create a service account: https://console.cloud.google.com/
# Steps:
#   1. Create or select a project
#   2. APIs & Services → Library → enable Google Drive API
#   3. IAM & Admin → Service Accounts → Create service account
#   4. Keys → Add key → JSON → save as service-account.json in project root
#   5. Share each Drive folder the bot may read with the service account
#      email (Viewer is enough)
#   6. NEVER commit this file (already in .gitignore)
# On Hugging Face, store the JSON content as the secret
# GOOGLE_SERVICE_ACCOUNT_JSON instead of uploading the file.
GOOGLE_APPLICATION_CREDENTIALS="./service-account.json"

# Drive access mode (link | search | both)
DRIVE_ACCESS_MODE="both"

# ==========================================
# FIREBASE
# ==========================================
# Create free Firebase project: https://firebase.google.com/
# Steps:
#   1. Create new project
#   2. Enable Firestore Database (free tier)
#   3. Project Settings → Service Accounts → Generate new key
#   4. Copy the JSON content below
FIREBASE_PROJECT_ID="your-project-id"
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
FIREBASE_CLIENT_EMAIL="your-service-account@project.iam.gserviceaccount.com"

# ==========================================
# SERVER & DEPLOYMENT
# ==========================================
# Port the HTTP server listens on (Hugging Face Docker Spaces use 7860)
PORT="7860"

# Public base URL of the bot, used to register the Telegram webhook and
# for health checks. On Hugging Face it is the direct Space URL:
# https://<owner>-<space-name>.hf.space (not huggingface.co/spaces/...)
PUBLIC_BASE_URL="https://your-username-your-space.hf.space"

# huggingface-only | github-huggingface
DEPLOYMENT_TARGET="github-huggingface"
```

UptimeRobot needs no variable: create an HTTP monitor pointing to
`$PUBLIC_BASE_URL/health` in its dashboard.

---

## Phase 6: Generate `docs/DEPLOYMENT.md` (Token-Optimized)

**Create minimal, checklist-style deployment guide:**

```markdown
# Deployment Guide — Token-Optimized

## Quick Path (Minimize tokens & time)

### Step 1: Local Setup (5 min)
```bash
npm install
cp .env.template .env
# Fill .env with API keys (use links in .env.template)
npm run build
npm run test:local
```

### Step 2: Choose Deployment (Pick ONE)

#### Option A: Hugging Face Spaces Only (Simplest)
1. Create Hugging Face account: https://huggingface.co
2. New Space → SDK `Docker` → Blank template
3. Push this repo to the Space git remote (README.md must start with the
   Space YAML header: `sdk: docker`, `app_port: 7860`)
4. Space Settings → Variables and secrets:
   - Add every key from `.env` as a secret
   - Paste the service account JSON as `GOOGLE_SERVICE_ACCOUNT_JSON`
5. The Space builds the Dockerfile automatically
6. Test: `curl https://{username}-{space}.hf.space/health`
7. Free CPU Spaces sleep after 48 hours without use; a sleeping Space
   misses webhook updates until a visit wakes it up
8. Some users report free Spaces failing to resolve api.telegram.org.
   Check the Space logs right after the first deploy; if the bot cannot
   reach Telegram, deploy the same Docker image to another host

#### Option B: GitHub + Hugging Face + CI/CD (Professional)
1. Push code to GitHub: `git push origin main`
2. Settings → Secrets and variables → Actions:
   - Secret `HF_TOKEN`: write token from https://huggingface.co/settings/tokens
   - Variable `HF_SPACE_ID`: your space ID (username/space-name)
   - Variable `BOT_ENDPOINT`: https://{username}-{space}.hf.space
3. On push, GitHub Actions builds and tests; it deploys only if tests pass
4. Monitor: Actions tab shows deploy status

### Step 3: Setup Uptime Monitoring (Pick ONE)

#### Option A: UptimeRobot (External, Reliable)
1. Create account: https://uptimerobot.com
2. Add Monitor → HTTP(S) → `https://{username}-{space}.hf.space/health`
3. Set interval: 5 minutes (free plan minimum)
4. Get alerts if bot goes down

#### Option B: GitHub Actions Scheduler (No extra service)
1. Already in `.github/workflows/uptime-check.yml`
2. Runs every 30 min by default; runs can be delayed
3. Opens one GitHub issue when the check fails
4. Private repos: each run uses Actions minutes; public repos: GitHub
   disables the schedule after 60 days without repo activity

### Step 4: Verify
```bash
# Test locally
npm run dev

# Test on deployed space
curl https://{username}-{space}.hf.space/health

# Check logs
./commands/logs.sh
```

### Troubleshooting
- **Bot not responding**: Check logs → `docs/BEST_PRACTICES.md` → Logging section
- **APIs failing**: Verify `.env` keys → `docs/API_SETUP.md`
- **Deploy failed**: See GitHub Actions tab for errors

**Token-saving tip**: Every time you deploy, check logs first before asking for help.
```

---

## Phase 7: Generate `commands/` Scripts

**Create executable scripts in `commands/` folder:**

Each script is **≤50 lines**, NO hardcoded secrets, safe to run.

**Available commands:**
- `setup.sh` — Install deps, validate .env keys
- `dev.sh` — Run dev server with .env check
- `build.sh` — Build TypeScript
- `test-local.sh` — Simulate webhook
- `deploy-hf.sh` — Deploy to Hugging Face
- `deploy-github.sh` — Push to GitHub
- `logs.sh` — Fetch HF/GitHub logs
- `cleanup.sh` — Remove .env, node_modules

**SECURITY RULE:** Scripts output NEVER logs secret values.
Use `[REDACTED]` when mentioning keys.

Example validation in `setup.sh`:
```bash
if [ -z "$TELEGRAM_BOT_TOKEN" ]; then
  echo "❌ TELEGRAM_BOT_TOKEN not set"
else
  echo "✅ TELEGRAM_BOT_TOKEN found (value: [REDACTED])"
fi
```

All scripts are version-controlled & shareable (safe).

---

## Phase 8: Generate `PROJECT_STATUS.md` (Engram-Synced)

**Create file that tracks project state:**

```markdown
# Project Status

**Last Updated**: {timestamp}
**Project**: {project-name}
**Created By**: create-telegram-agent-bot skill

## Setup Checklist

### APIs
- [ ] Telegram Bot Token (BotFather)
- [ ] Groq API Key
- [ ] OpenRouter API Key (if used)
- [ ] Google service account key (Google Cloud Console)
- [ ] Firebase Project (Firebase Console)

### Project Structure
- [x] agents/ folder created
- [x] AGENTS.md generated
- [x] CLOUD.md generated
- [x] docs/ generated
- [x] skills/ with Context7 and Superpowers pointers

### Deployment
- [ ] GitHub repository created
- [ ] Hugging Face Space created
- [ ] GitHub Actions configured
- [ ] Environment variables set
- [ ] Docker image tested locally
- [ ] Webhook verified
- [ ] Uptime monitoring active

### Best Practices
- [ ] Security checklist reviewed
- [ ] Error handling implemented
- [ ] Logging configured (no token logging)
- [ ] Rate limiting respected
- [ ] Firebase rules restricted

## Architecture Decisions

(Filled from Engram via `mem_search("{project-name}/scaffold")` when Engram is available)

## API Integration Status

| API | Status | Location |
|-----|--------|----------|
| Telegram | ⬜ Pending | `.env` |
| Groq | ⬜ Pending | `.env` |
| OpenRouter | ⬜ Pending | `.env` |
| Google Drive | ⬜ Pending | `service-account.json` |
| Firebase | ⬜ Pending | `.env` |

## Recommended Skills
- Context7 (install link in skills/context7/README.md)
- Superpowers (install link in skills/superpowers/README.md)

## Next Steps
1. Fill `.env` using links from `.env.template`
2. Read `docs/DEPLOYMENT.md` (token-optimized)
3. Read `docs/BEST_PRACTICES.md`
4. Deploy using Option A or B
5. Test locally with `npm run dev`
6. Monitor at {uptime-service-url}
```

---

## Phase 9: Ask User for Additional Skills

**After creating base structure, ask:**

```
Context7 and Superpowers pointers are always included.

Would you like to add any other skills to skills/?
Examples:
  - github-integration: Auto-create issues for errors
  - logging-observability: Structured logging patterns
  - testing-framework: Unit test templates
  - documentation-generator: Auto-docs from code

Enter skill names (comma-separated) or press Enter to skip:
```

For each requested skill:
- Create `skills/{skill-name}/SKILL.md` stub
- Reference it in `skills/README.md`

---

## Phase 10: Save to Engram

**After scaffold complete:**

```python
mem_save(
  title: f"Telegram agent bot scaffolded: {project_name}",
  type: "decision",
  topic_key: f"{project_name}/scaffold",
  content: f"""
  **What**: Full project scaffold for telegram-drive agent
  **Why**: Consistent structure, free-tier APIs, GitHub+HF+CI/CD
  **Where**: {project_name}/ directory
  **Learned**:
  - Groq for speed, OpenRouter for model variety and fallback
  - GitHub+HF CI/CD requires HF_TOKEN in GitHub Secrets
  - UptimeRobot is more reliable than the GitHub Actions scheduler
  - Firestore free tier (Spark): 50K reads and 20K writes per day
  **Decisions Made**:
    - Models: {models}
    - Drive Mode: {drive_mode}
    - Deployment: {deployment}
    - Monitoring: {monitoring}
  """
)
```

Then create `PROJECT_STATUS.md` in the project (also save to Engram for reference).

---

## Phase 11: Final Instructions to User

**Display completion message:**

```
✅ Scaffold complete!

📁 Project: {project-name}/

🚀 Quick start:
1. cd {project-name}
2. ./commands/setup.sh (install deps, validate .env)
3. Fill .env using links from .env.template
4. ./commands/dev.sh (start locally)
5. ./commands/deploy-hf.sh (or deploy-github.sh)

📚 Docs (all ≤70 lines):
  - docs/DEPLOYMENT.md (choose HF or GitHub path)
  - docs/API_SETUP.md (get each API key)
  - docs/BEST_PRACTICES.md (security rules)
  - agents/README.md (architecture)
  - AGENTS.md (main hub)

🔨 Commands (all in commands/ folder):
  - ./commands/setup.sh — Install & validate
  - ./commands/dev.sh — Local development
  - ./commands/deploy-hf.sh — Deploy to HF
  - ./commands/deploy-github.sh — Push to GitHub
  - ./commands/logs.sh — View deployment logs
  - ./commands/cleanup.sh — Clean local files

💡 Tip: Commands never log secrets. Use [REDACTED] for sensitive values.

✨ Your agents/ folder is the brain. AGENTS.md links to it.
CLOUD.md refs AGENTS.md for architectural details.
```

---

## Key Design Principles

1. **Token-Optimized Docs**: Every guide is minimal, step-by-step, no fluff
2. **Free-Tier APIs Only**: Zero cost for development & small-scale use
3. **Engram Synced**: PROJECT_STATUS.md auto-updates from Engram decisions
4. **Secure Starting Point**: Security checklist, error handling and logging patterns; the user still tests with real credentials
5. **Skills-Aware**: Points to Context7 and Superpowers instead of copying them; extensible for more
6. **GitHub + HF**: Professional deployment with CI/CD (user can choose)
7. **Monitoring**: Two options (UptimeRobot or GitHub Actions); user chooses

---

## Documentation Standards (70-Line Limit)

**EVERY `.md` file generated MUST be ≤70 lines (non-empty lines).**

This prevents agent saturation when files are read by AI models.

**Exception:** Reference files (`references/`) can be longer if needed.

**Enforcement:**
- Count non-empty lines in each generated .md
- If exceeding 70, split into sub-files + index
- Example: Long guide → split into:
  - `API_SETUP.md` (70 lines) → overview
  - `API_SETUP_TELEGRAM.md` (70 lines) → detailed telegram setup
  - `API_SETUP_FIREBASE.md` (70 lines) → firebase details

**Why 70 lines?**
- Prevents token waste when agents read docs
- Forces clarity & focus (no fluff)
- Easier to navigate for humans
- AI can hold full file in context

---

## Troubleshooting

**Q: "Too many files, too complex"**
A: Start with Hugging Face Spaces only. Add GitHub + CI/CD later.

**Q: "How do I get API keys?"**
A: See `.env.template` — each variable has a direct link.

**Q: "What's the difference between drive access modes?"**
A: See `agents/drive-access-modes.md` (auto-generated, includes examples).

**Q: "Bot not responding"**
A: Check `docs/BEST_PRACTICES.md` → Logging section. Never log tokens.

**Q: "How do I update the project?"**
A: Use your usual planning workflow (for example ODD in gentle-ai) and update
`PROJECT_STATUS.md` with each change. With Engram, save decisions under
`{project-name}/...` topic keys.
