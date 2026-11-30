# Vibe Coding: 100-Project Engineering Journey

A structured, hands-on journey from beginner web development to production-grade full-stack systems, SaaS, distributed systems, RAG, AI agents, and autonomous platforms.

## How this repository is used

- **GitHub** is the source of truth for executable code, project documentation, architecture decisions, tests, and version history.
- **Notion** is the learning and progress dashboard: project status, concept mastery, engineering journal, milestones, and retrospectives.
- **ChatGPT** coordinates teaching, planning, code review, explanations, and milestone updates across both knowledge bases.

This is coordinated synchronization during active ChatGPT sessions, not a continuous background sync service.

## Repository layout

```text
.
├── README.md
├── LEARNING_SYSTEM.md
├── ROADMAP.md
├── SYNC_PROTOCOL.md
├── .gitignore
├── templates/
│   └── project-starter/
│       ├── README.md
│       ├── ARCHITECTURE.md
│       ├── DECISIONS.md
│       └── RETROSPECTIVE.md
└── projects/
    ├── 001-personal-profile-website/
    ├── 002-interactive-calculator/
    └── ... (one folder per project)
```

Each project folder will contain only the structure needed for that project's scope. Beginner frontend projects will not be forced into artificial backend/database layers.

## Learning rules

1. Build in increasing complexity; understand each layer before adding another.
2. Add dependencies and services only when a requirement justifies them.
3. Explain what each important component does, why it exists, and how it fits the system.
4. Never mark a concept mastered merely because generated code works. Mastery requires independent explanation and demonstration.
5. Keep secrets out of Git. Commit `.env.example`, never real `.env` files, tokens, credentials, or personal data.

## Progress tracking

See [LEARNING_SYSTEM.md](LEARNING_SYSTEM.md), [ROADMAP.md](ROADMAP.md), and [SYNC_PROTOCOL.md](SYNC_PROTOCOL.md).

## Notion learning workspace

- [Vibe Coding HQ](https://app.notion.com/p/42891bd27fa88157ac25f2f5fc9ee79a)
- [100-Project Tracker](https://app.notion.com/p/42891bd27fa881eb9f9be5f7e1d2a77a)
- [Concept Mastery](https://app.notion.com/p/42891bd27fa881c98e89e42eac932d6c)
- [Engineering Journal](https://app.notion.com/p/42891bd27fa88191b675f5acf46ae428)

## Current learning state

Project 001 (Personal Profile Website) is in **Planning**. Projects 002–100 are in **Backlog**. Repository scaffolding and knowledge-base setup do not count as completed project implementations or concept mastery.
