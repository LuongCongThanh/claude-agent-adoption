# Claude Code Entrypoint

Follow [`AGENTS.md`](AGENTS.md) for shared repository rules, workflow, review, Git and completion requirements.

## Project context

- Project: `{{PROJECT_NAME}}`
- Stack: `{{STACK}}`
- Task tracker: `{{TASK_TRACKER}}`
- Main conventions: `{{CONVENTIONS_PATH}}`

## Load the right context

Before changing code:

1. Read `AGENTS.md`.
2. Read the task or acceptance criteria.
3. Read applicable rules and conventions.
4. Read relevant architecture, domain and ADR documents.

## Use project controls

- Use project skills by their plain names.
- Follow project hooks and permissions.
- Use repository scripts from `package.json` or the project task runner.
- Do not bypass a blocker or hook.

## Finish

Before reporting completion:

- Compare the result to the request.
- Inspect the final diff.
- Run the applicable verification commands.
- Report commands actually run and remaining gaps.
