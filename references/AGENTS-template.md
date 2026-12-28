# AGENTS.md Template

This file is the entry point for AI agents and new contributors. Details live in `agents/`.

## Quick Navigation

- **`agents/README.md`**: overview of the agents in this project
- **`agents/telegram-drive-bot.md`**: main agent specification
- **`agents/drive-access-modes.md`**: how the bot reaches Google Drive files
- **`agents/api-integration.md`**: how each API (Groq, OpenRouter, Firebase) is integrated

## About This Project

A **Telegram AI agent** that reads files from Google Drive and answers questions about them.

### Key Components
1. **Telegram bot** (grammY): chat interface, restricted to `TELEGRAM_ALLOWED_USER_IDS`
2. **Google Drive access**: link-based or search-based, through a service account
3. **AI engine**: Groq (primary) with optional OpenRouter fallback
4. **Persistence**: Firebase Firestore stores conversation history

### Deployment and Environment Setup
See **`CLOUD.md`**.

### Best Practices and Security
See **`docs/BEST_PRACTICES.md`**.

### Step-by-Step Deployment
See **`docs/DEPLOYMENT.md`** (short checklist, about 5 minutes to read).

---

**Note**: `CLOUD.md` points here for architecture. Start here when onboarding or reviewing the project structure.
