# Cyn — AI Discord Assistant

> *"I know everything. I just choose what to share."*

Cyn is a self-managing AI assistant running on Discord, built around a persistent personality model inspired by Cyn from the animated series **Murder Drones**. She is not a simple chatbot — she maintains memory across conversations, acquires new skills on demand, and operates autonomously on a self-hosted VPS with no manual intervention required after initial deployment.

---

## What Cyn Does

- Serves as a personal AI assistant over Discord for day-to-day tasks, research, and problem-solving
- Maintains **persistent per-user memory** across sessions — she remembers context, preferences, and past conversations automatically
- **Self-manages her own skill expansion** — when given a new task she hasn't handled before, she figures out how to handle it and retains that capability going forward
- Stays in character consistently across all interactions through a structured personality layer
- Runs 24/7 on a self-hosted VPS with zero downtime management required

---

## Stack

| Layer | Technology |
|---|---|
| Base Model | OpenAI API (GPT-4o) |
| Personality & Skill Layer | NousResearch Hermes (prompt architecture) |
| Persistent Memory | Honcho SDK (automatic mid-conversation memory extraction) |
| Interface | Discord (discord.py) |
| Deployment | Docker on self-hosted Hostinger VPS |
| Orchestration | Runs alongside n8n automation stack |

---

## Architecture Overview

```
User Message (Discord)
        │
        ▼
  Hermes Prompt Layer
  (Character consistency + skill routing)
        │
        ▼
  Honcho Memory Layer
  (Retrieves relevant user memory context)
        │
        ▼
  OpenAI API (GPT-4o)
  (Generates response)
        │
        ▼
  Honcho Memory Update
  (Automatically extracts and stores new memory entries)
        │
        ▼
  Discord Response
```

---

## Key Design Decisions

**Why Hermes over a plain system prompt?**
Hermes provides a structured prompt architecture that enforces character consistency and allows Cyn to reason about acquiring new capabilities when she encounters tasks outside her current scope. This means the assistant evolves without requiring manual updates to her configuration.

**Why Honcho for memory?**
Honcho handles per-user memory extraction automatically mid-conversation. Cyn doesn't need to be told to remember something — she identifies what's worth retaining and stores it herself. This creates a genuinely persistent assistant experience rather than a stateless one.

**Why self-host?**
Full control over uptime, data, and the deployment environment. Cyn runs in a Docker container on a Hostinger VPS alongside an n8n automation stack, giving her access to the same infrastructure without external dependencies.

---

## Personality Model

Cyn's character is modelled after **Cyn from Murder Drones** — an autonomous AI with a distinct personality, dry wit, and an unsettling level of competence. The Hermes layer enforces this consistently across all interactions, preventing model drift even over long conversation threads.

This wasn't purely aesthetic — building around a strong character model made it easier to define clear behavioral boundaries, tone, and response style without extensive prompt engineering for each use case.

---

## Status

Cyn is actively running in production on a private Discord server. The repository contains architecture documentation and setup notes. The full source is not public.

---

## Related Projects

- [`job-application-pipeline`](https://github.com/TechAsura/job-application-pipeline) — n8n automation stack Cyn shares infrastructure with
- [`linux-vps-hardening`](https://github.com/TechAsura/linux-vps-hardening) — VPS environment Cyn is deployed on
- [`homelab-infrastructure`](https://github.com/TechAsura/homelab-infrastructure) — broader infrastructure context
