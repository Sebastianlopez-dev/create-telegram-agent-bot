# Create Telegram Agent Bot

**A Claude Code skill that turns one prompt into a ready-to-deploy Telegram bot that reads Google Drive files and answers questions about them with AI.**

General agents such as Hermes, ChatGPT or Claude can already read your Drive. They are built for one owner and carry broad powers: a terminal, email, every file you can open. This skill applies a different technique: it generates a **narrow, single-purpose bot** that reads only the folders you share with it, cannot write or run commands, and answers only allowlisted users. That makes it safe to hand to people who should not get your agent, such as a client team, students or a support group.

You describe the bot in a sentence; Claude asks how it should reach Drive, which model it should use (Groq, OpenRouter, or Groq with OpenRouter fallback) and where to deploy it, then writes a TypeScript project with a grammY Telegram handler, a Google Drive service, Firebase persistence, a Dockerfile, GitHub Actions workflows and short setup guides. Three evaluation cases check the generated project structure, and the author's recorded run passed 30 of 30 assertions. What is not proven yet: the evaluations do not call live APIs or deploy anything, the per-assertion checks are not yet stored in this repository, and the generated API calls are starting code you finish and test with your own credentials. The project shows skill design for AI agents, security by default (secret handling, user whitelists, webhook verification) and a test-gated CI/CD pipeline.

## Get started

Requires Claude Code, Git and Node.js 22 or newer. The skill can also use Engram for project memory; it works without it.

From the directory where you want to create your bot:

```bash
mkdir -p .claude/skills
git clone https://github.com/Sebastianlopez-dev/create-telegram-agent-bot.git .claude/skills/create-telegram-agent-bot
```

To use it in every project instead, clone it into `~/.claude/skills/create-telegram-agent-bot`.

Open Claude Code and enter:

```text
/create-telegram-agent-bot Create a Telegram bot called my-drive-reader that uses Groq and deploys to Hugging Face Spaces.
```

Answer the prompts, then follow `docs/DEPLOYMENT.md` in the generated project. You'll need accounts and keys for the services you choose; `.env.template` links to each console.

## When to use it instead of a general agent

| Need | General agent | Bot from this skill |
|---|---|---|
| Ask your own Drive questions | Best choice | Not needed |
| Let other people query one shared folder | Exposes everything the agent can reach | Only that folder, read-only |
| Strict who-can-ask control | Depends on the agent's setup | Allowlist of user IDs, enforced in code |
| Predictable cost and behavior | Varies with each task | One job and one model |
| Audit what the bot can do | Large tool surface | Small codebase you can read in an afternoon |

Use a general agent for personal work. Use this technique when the answer to "who will talk to it?" is "someone other than me".

## How it works

1. **Capture intent.** Claude asks for the model, the Drive access mode, the deploy target and the uptime monitor.
2. **Check memory.** With Engram, it reuses earlier decisions for the same project.
3. **Generate.** It writes the project from [SKILL.md](SKILL.md) and the [templates](references/).
4. **Hand over.** It prints the setup checklist and the next commands.

```text
Telegram user ──► grammY webhook ──► agent core ──► Groq / OpenRouter
                       │                  │
                       ▼                  ▼
                Firebase Firestore   Google Drive (service account)
```

## What it generates

- grammY Telegram handler with a user whitelist and webhook secret check.
- Google Drive service with link-based and search-based modes.
- Groq or OpenRouter model configuration, with an optional fallback.
- Firebase Firestore persistence and an `.env.template` with links to each API console.
- Multi-stage Dockerfile for Hugging Face Docker Spaces or any Docker host.
- GitHub Actions workflows: deploy only after build and tests pass, plus an optional uptime check.
- Short guides (`AGENTS.md`, `CLOUD.md`, `docs/`), each kept under 70 lines so agents and people can read them whole.

## Evaluation

[evals/evals.json](evals/evals.json) defines 3 scaffold cases: a simple Hugging Face bot, a GitHub plus Hugging Face CI/CD setup, and a rebuild of an existing bot. The [manifest](manifest.json) records 3 of 3 cases and 30 of 30 assertions passing on 2026-03-24.

These tests cover the generated project structure only. They do not cover live integrations, deployment or production reliability.

## Known limitations

- Claude writes the files on each run, so output varies between runs.
- Free Hugging Face Spaces sleep after 48 hours without use and miss Telegram updates while asleep.
- Some users report free Spaces failing to resolve `api.telegram.org`. Check the Space logs after the first deploy.
- Google Drive access uses a service account, so users must share folders with the service account email.

## More

- [Skill instructions](SKILL.md)
- [Evaluation cases](evals/evals.json)
- [Reference templates](references/)
- [Claude Code skill setup](https://code.claude.com/docs/en/skills)

MIT licensed. See [LICENSE](LICENSE).
