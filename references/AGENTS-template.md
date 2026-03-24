# AGENTS.md Template

This file references the detailed agent documentation in the `agents/` folder.

## Quick Navigation

For detailed architecture, agent specifications, and implementation guides, see:

- **`agents/README.md`** — Overview of all agents in this project
- **`agents/telegram-drive-bot.md`** — Main agent specification
- **`agents/drive-access-modes.md`** — How users can access their Google Drive
- **`agents/api-integration.md`** — How each API (Grok, Open Router, Firebase) is integrated

## About This Project

This is a **Telegram-based AI agent** that reads files from users' Google Drive and answers questions about them.

### Key Components
1. **Telegram Bot** — Interface for users to chat
2. **Google Drive Access** — Two modes: link-based or search-based
3. **AI Engine** — Grok (primary) or Open Router (fallback)
4. **Persistence** — Firebase Firestore stores conversation history

### For Deployment & Environment Setup
→ See **`CLOUD.md`**

### For Best Practices & Security
→ See **`docs/BEST_PRACTICES.md`**

### For Step-by-Step Deployment
→ See **`docs/DEPLOYMENT.md`** (token-optimized, ~5 min read)

---

**Note**: CLOUD.md references this file for architectural details. Always start here when onboarding new team members or reviewing project structure.
