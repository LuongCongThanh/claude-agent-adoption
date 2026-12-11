# Agent Repository Policy

## Purpose

This file is the shared source of truth for repository conventions and agent execution.

## Entry points

- `CLAUDE.md`: Claude-specific entrypoint.
- `AGENTS.md`: shared repository policy.
- Project skills: `{{SKILLS_PATH}}`
- Rules/instructions: `{{RULES_PATH}}`

## Task routing

- Ambiguous requirements: clarify before changing files.
- Medium/large change: create or update a specification.
- Implementation: follow the repository workflow.
- Bug: diagnose root cause before fixing.
- Review: read-only and evidence-based.
- Git/GitHub writes: require explicit authorization.

## Conventions

- Coding style: `{{CODING_STYLE_PATH}}`
- Architecture: `{{ARCHITECTURE_PATH}}`
- API: `{{API_CONVENTIONS_PATH}}`
- Database: `{{DATABASE_CONVENTIONS_PATH}}`
- Testing: `{{TESTING_CONVENTIONS_PATH}}`
- Domain glossary: `{{GLOSSARY_PATH}}`

## Execution

- Read the relevant task and acceptance criteria.
- Preserve existing work and unrelated changes.
- Make the smallest complete change.
- Do not overwrite or revert user-owned work.
- Ask before consequential or irreversible actions.

## Verification

Run applicable checks from `{{VERIFICATION_PATH}}`.

Report:

- What changed.
- What was verified.
- Commands actually run.
- Remaining gaps or blockers.
