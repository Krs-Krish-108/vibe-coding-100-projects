# Learning and Engineering Workflow

## Roles of each system

| System | Responsibility |
|---|---|
| ChatGPT | Tutor, planner, implementation guide, reviewer, milestone coordinator |
| GitHub | Code, technical documentation, tests, commits, architecture history |
| Notion | Roadmap progress, concept mastery, engineering journal, project retrospectives |
| Local workspace | Active working copy and runtime environment |

## Project lifecycle

Adapt these gates to the project's size. Do not invent backend or deployment work for a static beginner project.

1. **Kickoff and scope**: problem, target user, user stories, requirements, acceptance criteria.
2. **Architecture and plan**: modules, data flow, stack, dependencies, integrations, folder structure.
3. **Core implementation**: a working main vertical slice.
4. **Integration and quality**: relevant frontend/backend/database/service integration, tests, security and error handling.
5. **Release and retrospective**: verified release or local run, documentation, lessons, unresolved work.

## Learning expectations

For every major technology or concept, capture:
- What it is and the problem it solves.
- Where it belongs in the system.
- Why it was selected over reasonable alternatives.
- How data/control flows through it.
- Failure modes, trade-offs, and security implications where relevant.
- A small independent exercise or explanation that demonstrates understanding.

Concept mastery states:
- Not understood
- Practicing
- Mastered
- Needs revision

"Mastered" requires the learner to explain the concept and implement or adapt it independently.

## Dependency and architecture discipline

- Start with the simplest architecture that meets the requirements.
- Avoid speculative infrastructure (for example Redis, Kafka, microservices, or cloud services) until a concrete need appears.
- Record every meaningful dependency and integration with its purpose and alternatives.
- Separate application code from configuration and secrets.
- Prefer modularity that reflects actual domain boundaries, not folder-count theatre.

## Git workflow

- `main` should represent the stable learning portfolio.
- Use short-lived branches for meaningful features or fixes when useful.
- Prefer clear commit messages, for example:
  - `feat(project-008): add student CRUD`
  - `fix(project-008): validate duplicate email`
  - `docs(project-008): explain API setup`
- Never commit credentials, API keys, tokens, real `.env` files, or private user data.
