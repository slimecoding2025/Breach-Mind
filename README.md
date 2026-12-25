# BreachMind

AI-assisted adversary emulation: describe a tech stack and get an attack flow mapped to MITRE ATT&CK, with remediation tips for defenders.

**Live:** https://breach-mind.vercel.app

## Features

- Infrastructure description or preset as input
- Four-phase attack graph (reconnaissance, initial access, privilege escalation, exfiltration/persistence)
- Severity, tools and remediation per step
- Export to JSON or Markdown
- Offline sample scenario when no API key is set or the AI call fails

## Stack

Next.js, React, TypeScript, Tailwind CSS, React Flow, Drizzle ORM, OpenRouter.

## Run

```bash
npm install
npm run dev
```

Environment variables (`.env`):

| Name | Purpose |
|---|---|
| `OPENROUTER_API_KEY` | AI generation (server side) |
| `DATABASE_URL` | PostgreSQL, used by the `/api/health` check |

## Responsible use

For authorised adversary emulation and blue-team training only.
