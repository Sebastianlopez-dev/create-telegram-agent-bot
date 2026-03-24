---
name: create-telegram-agent-bot
description: Bootstrap a production-ready Telegram bot with Google Drive integration, AI models (Groq/Open Router), and Firebase persistence. Use when the user says "create telegram agent", "build telegram bot with drive access", "scaffold a telegram agent", or when they want to create an autonomous agent that reads user Google Drive files via Telegram. This skill generates complete project structure, .env setup guide with direct API links, deployment pipeline (GitHub + Hugging Face + GitHub Actions), uptime monitoring, best practices checklist, and integrates Context7 and SuperPowers skills. Always triggers for telegram + agent + drive combinations, even if phrased casually.
compatibility: Requires Claude Code environment with git, Node.js, and engram memory access. Skills bundled: Context7, SuperPowers (both auto-included).
---

# Create Telegram Agent Bot — Skill

## Overview

This skill scaffolds a **production-grade Telegram agent** that:
- Accesses users' Google Drive files (two access modes)
- Uses free-tier AI models (Groq, Open Router)
- Persists messages in Firebase
- Deploys to Hugging Face + GitHub Actions CI/CD
- Includes uptime monitoring & token-optimized docs

**Output:** Complete project structure in `<project-name>/` with:
- `agents/` — Core agent logic (brain of the project)
- `AGENTS.md` — Links to `agents/` documentation
- `CLOUD.md` — Deployment & environment setup
- `PROJECT_STATUS.md` — Live status synced with Engram
- `docs/` — Deployment guides (token-optimized)
- `skills/` — Context7 + SuperPowers + custom skills
- `.env.template` — API setup with direct links
- Dockerfile + GitHub Actions CI/CD
- `src/` — Starter code (telegram handler, drive service, firebase persistence)

---

## Phase 1: Capture Intent

When invoked with project name, clarify:

1. **Project Name**: `{name}` → creates `{name}/` folder
2. **AI Models**: Which to use?
   - `groq` (Groq API, free tier, very fast)
   - `openrouter` (Open Router, multiple free models)
   - `both` (fallback chain: Groq → Open Router)
3. **Google Drive Access Mode**:
   - `link-based`: User provides shareable link → bot reads that folder only
   - `search-based`: Bot searches by folder name in user's Drive
   - `both`: Support both modes
4. **Deployment Target** (choose one):
   - `huggingface-only`: Simplest (HF Spaces only)
   - `github-huggingface`: Professional (GitHub + HF + auto CI/CD)
5. **Uptime Monitoring** (present both options):
   - `uptime-robot`: External service (Uptime Robot), ping every 5 min
   - `github-actions`: Scheduler in GitHub Actions (if GitHub chosen)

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
   mem_search(query: "architecture decision sdd", project: "{project-name}")
   ```
   - If SDD active → note it in `PROJECT_STATUS.md`
   - If decisions exist → reference them

3. **Check for existing best practices:**
   ```
   mem_search(query: "best practices", project: "{project-name}")
   ```

**Store decision in Engram:**
```
mem_save(
  title: "Telegram Agent Bot scaffolded",
  type: "decision",
  topic_key: "sdd/{project-name}/scaffold",
  content: """
  **What**: Scaffolded telegram-drive agent with GitHub + HF + CI/CD
  **Why**: Production-ready structure, free tier APIs, auto-deployment
  **Where**: {project-name}/ directory
  **Decided**: Models={models}, DriveMode={drive-mode}, Deployment={deployment}
  """
)
```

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
 ✓ OAuth: Use Google OAuth 2.0 (never hardcode tokens)
 ✓ Telegram: Validate Bot token + ALLOWED_USER_IDS whitelist
 ✓ User IDs: Only store numeric ID, never username
 ✓ Rate Limiting: Respect Telegram API limits

⛔ DEPLOYMENT:
 ✓ Firebase Rules: Default deny; whitelist specific users
 ✓ Google Drive: Use Service Account (not personal OAuth)
 ✓ GitHub Secrets: Encrypt API keys at rest
 ✓ HF Space Secrets: Mark as private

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
│       ├── context7.md              (How Context7 is used)
│       └── superpowers.md           (Best practices via SuperPowers)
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
│   │   ├── SKILL.md                 (Context7 documentation)
│   │   └── references/
│   │       └── example-queries.md
│   │
│   ├── superpowers/
│   │   ├── SKILL.md                 (SuperPowers checklist)
│   │   └── references/
│   │       └── best-practices.md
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
memory.db
```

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
# Format: 123456789 (numbers only, no @)
TELEGRAM_ALLOWED_USER_IDS="your-numeric-id-only"

# ==========================================
# AI MODELS (FREE TIER)
# ==========================================

# OPTION A: Groq (Recommended for speed)
# Get free API key: https://console.groq.com/
# Sign up → create API key → copy here
GROQ_API_KEY="your-groq-key-here"

# OPTION B: Open Router (Multiple models)
# Get free API key: https://openrouter.ai/
# Sign up → API Keys → copy here
OPENROUTER_API_KEY="your-openrouter-key-here"
OPENROUTER_MODEL="openrouter/free"  # or specify model

# Which to use? (groq | openrouter | both)
AI_PROVIDER="groq"

# ==========================================
# GOOGLE DRIVE
# ==========================================
# Create OAuth 2.0 credentials: https://console.cloud.google.com/
# Steps:
#   1. Create new project
#   2. Enable Google Drive API
#   3. Create OAuth consent screen (External)
#   4. Create OAuth 2.0 Desktop Application credentials
#   5. Download JSON → save as service-account.json in project root
#   6. NEVER commit this file (already in .gitignore)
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
# DEPLOYMENT & MONITORING
# ==========================================
# For Hugging Face Spaces webhook (if using HF uptime check)
HUGGING_FACE_SPACES_URL="https://huggingface.co/spaces/your-username/project-name"

# For uptime monitoring webhook (if using Uptime Robot)
UPTIME_CHECK_URL="https://uptime.kuma.com/api/push/xxxx"

# Database path (local development only)
DB_PATH="./memory.db"

# ==========================================
# DEPLOYMENT OPTION (Set one)
# ==========================================
# huggingface-only | github-huggingface
DEPLOYMENT_TARGET="github-huggingface"

# If GitHub: your repo URL
GITHUB_REPO_URL="https://github.com/your-username/your-repo"

# If Hugging Face: your space URL
HUGGINGFACE_SPACE_URL="https://huggingface.co/spaces/your-username/your-space"
```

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
2. Create Space → `+New Space` → Select `Docker`
3. Connect GitHub repo (or upload files manually)
4. Add secrets in Space Settings:
   - Copy all vars from `.env` → Space Secrets
5. Space runs Dockerfile automatically
6. Test webhook: `curl https://{username}-{space}.hf.space/webhook`

#### Option B: GitHub + Hugging Face + CI/CD (Professional)
1. Push code to GitHub: `git push origin main`
2. Create GitHub Actions secret (Settings → Secrets):
   - `HF_TOKEN`: Get from https://huggingface.co/settings/tokens
   - `HF_SPACE_ID`: Your space ID (username/space-name)
3. GitHub Actions auto-builds & deploys on push
4. Monitor: Actions tab shows deploy status

### Step 3: Setup Uptime Monitoring (Pick ONE)

#### Option A: Uptime Robot (External, Reliable)
1. Create account: https://uptimerobot.com
2. Add Monitor → HTTP(S) → paste webhook URL from Step 2
3. Set interval: 5 minutes
4. Get alerts if bot goes down

#### Option B: GitHub Actions Scheduler (No extra service)
1. Already in `.github/workflows/uptime-check.yml`
2. Runs every 5 min automatically
3. Pings your bot to keep it alive

### Step 4: Verify
```bash
# Test locally
npm run dev

# Test on deployed space
curl https://{space-url}/health

# Check logs
npm run logs:hf  # or logs:github
```

### Troubleshooting
- **Bot not responding**: Check logs → `docs/BEST_PRACTICES.md` → Logging section
- **APIs failing**: Verify `.env` keys → `docs/API_SETUP.md`
- **Deploy failed**: See GitHub Actions tab for errors

**Token-saving tip**: Every time you deploy, check logs first before asking for help.
```

---

## Phase 6: Generate `commands/` Scripts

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
- [ ] Open Router API Key (OpenRouter)
- [ ] Google Drive OAuth (Google Cloud Console)
- [ ] Firebase Project (Firebase Console)

### Project Structure
- [x] agents/ folder created
- [x] AGENTS.md generated
- [x] CLOUD.md generated
- [x] docs/ generated
- [x] skills/ with Context7 + SuperPowers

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

(Auto-populated from Engram via `mem_search("sdd/{project-name}/scaffold")`)

## API Integration Status

| API | Status | Location |
|-----|--------|----------|
| Telegram | ⬜ Pending | `.env` |
| Groq | ⬜ Pending | `.env` |
| Open Router | ⬜ Pending | `.env` |
| Google Drive | ⬜ Pending | `service-account.json` |
| Firebase | ⬜ Pending | `.env` |

## Skills Integrated
- Context7 ✅
- SuperPowers ✅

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
Context7 and SuperPowers are always included.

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
  topic_key: f"sdd/{project_name}/scaffold",
  content: f"""
  **What**: Full project scaffold for telegram-drive agent
  **Why**: Production-ready, free-tier APIs, GitHub+HF+CI/CD
  **Where**: {project_name}/ directory
  **Learned**:
  - Groq API fastest for speed, Open Router for variety
  - GitHub+HF CI/CD requires HF_TOKEN in GitHub Secrets
  - Uptime Robot more reliable than GitHub Actions scheduler
  - Firebase free tier: 50K reads/day (sufficient for single user)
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
4. **Production-Ready**: Includes security checklist, error handling, logging patterns
5. **Skills-First**: Context7 + SuperPowers always present; extensible for more
6. **GitHub + HF**: Professional deployment with CI/CD (user can choose)
7. **Monitoring**: Two options (Uptime Robot or GitHub Actions); user chooses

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
A: Use SDD (`/sdd-new {change-name}`). It auto-updates PROJECT_STATUS.md via Engram.
