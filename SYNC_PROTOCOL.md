# GitHub ↔ Notion Sync Protocol

## Purpose

Keep the engineering evidence in GitHub aligned with the learning/progress record in Notion.

This is a manual, tool-assisted workflow performed during active ChatGPT sessions. It is not a continuously running or guaranteed real-time two-way sync.

## Source-of-truth boundaries

### GitHub owns
- Source code and project assets.
- Technical README and setup instructions.
- Architecture and data-flow documentation.
- Dependency and integration rationale.
- Tests, CI results, deployment configuration (without secrets).
- Engineering decision records and retrospective details.
- Commit and release history.

### Notion owns
- Overall project pipeline and status.
- Learning goals and milestone progress.
- Concept mastery and independent-demo evidence.
- Engineering journal entries.
- Cross-project learning patterns and review reminders.
- Links to repository folders, commits, docs, and deployed apps.

### ChatGPT coordinates
At a milestone, inspect the relevant repository files and evidence first. Then update GitHub documentation as needed and update the matching Notion project and journal records. Do not infer tests, deployment, or mastery without evidence.

## Milestone gates

1. **Kickoff**: scope and acceptance criteria agreed.
2. **Architecture**: technical plan, dependencies, integrations and folder structure documented.
3. **Core implementation**: main user flow works.
4. **Integration and quality**: applicable integrations, tests, validation, security and error handling checked.
5. **Release and retrospective**: release verified, docs complete, lessons and next steps captured.

Small projects may combine gates or omit irrelevant ones.

## Minimum milestone update payload

Update the appropriate GitHub project documentation and Notion records with:
- Project ID and status.
- Milestone name and date.
- Concepts learned and current mastery state.
- Stack and technology choices.
- Dependencies and why they are needed.
- Third-party integrations and their purpose.
- Architecture decisions and trade-offs.
- Bugs, root causes, and fixes.
- Test evidence and deployment/release evidence.
- Unresolved tasks and next milestone.
- Links to relevant GitHub files and commits.

## Conflict handling

- Code and technical implementation details are resolved in GitHub.
- Learning status and mastery are resolved in Notion using evidence.
- If GitHub and Notion disagree, inspect the latest commit and latest Notion entry, then reconcile explicitly. Do not silently overwrite a newer record.
- Never mark a project complete or a concept mastered just to make dashboards look tidy.

## Security

Never place secrets, tokens, passwords, private user data, or real `.env` contents in either public GitHub documentation or Notion. Use placeholders in examples and `.env.example` for variable names only.
