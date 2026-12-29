# Repository Guidelines

# >>> aiproj managed instructions
## Aiproj Local Workspace

This repository uses A-mode:

- `.ai-local/dev/`: disposable experiments, diagnostic scripts, temporary test code, and generated intermediate artifacts.
- `.ai-local/references/`: user-provided reference material. Treat as read-only unless explicitly instructed otherwise.
- `.ai-local/bak/`: local backups. Do not treat backups as current source unless explicitly instructed.
- `.ai-local/scratch-docs/`: AI-generated drafts, plans, investigations, and temporary notes that should not be committed.
- `.ai-local/scratch-docs/decisions/`: local decision records that capture context, choices, reasons, and consequences. Do not reopen accepted decisions without new evidence or an explicit user request.

### AI-Generated Working Documents

- Store AI-generated requirements, research, investigations, design drafts, implementation plans, test notes, and handoffs under `docs/` or the matching `.ai-local/scratch-docs/` subdirectory. This rule overrides generic tool or Skill defaults for `docs/`.
- `docs/` is a local alias of `.ai-local/scratch-docs/`; its contents are local-only and must not be committed.
- Keep `README.md` and `project-docs/` for adopted, durable project facts. Even approved or completed workflow documents remain local unless the user explicitly asks to adopt their verified facts.
- When implementation changes verified project facts, update the matching `README.md` or `project-docs/` file in the same task. Record the resulting verified facts rather than copying the working document.

The root `README.md` is the project entry point. Long-term project documentation lives in `project-docs/`.

Detected or selected profile: `python`.
Project-local skipped documentation duties: `none`.

## Scope and Review Rules

- Use `project-docs/00-project-scope.md` to evaluate goals, scope boundaries, constraints, and acceptance criteria. Do not expand work listed as out of scope without an explicit user request.
- Follow `project-docs/10-code-review.md` during code reviews. Record user-approved project-specific review requirements in that file.

## Documentation Map

- `project-docs/00-project-scope.md`: Define goals, users, scope boundaries, requirements, constraints, and acceptance criteria.
- `project-docs/01-project-background.md`: Record verified project context, users, business goals, and success criteria.
- `project-docs/02-architecture.md`: Record the current system architecture, module boundaries, dependencies, and important design decisions.
- `project-docs/03-database.md`: Record database engines, schema ownership, migration commands, table notes, and data caveats.
- `project-docs/04-api.md`: Record public and internal API contracts, request/response conventions, auth, and compatibility notes.
- `project-docs/05-code-style.md`: Record project-specific coding rules that cannot be reliably inferred from the codebase.
- `project-docs/06-testing-strategy.md`: Record test levels, commands, coverage expectations, fixtures, and known testing limitations.
- `project-docs/07-deployment.md`: Record deployment targets, release flow, required services, rollback notes, and operational checks.
- `project-docs/08-environments.md`: Record how to start the project in local, test, staging, and production-like environments.
- `project-docs/09-known-issues.md`: Record traps, incident notes, recurring failures, and verified solutions.
- `project-docs/10-code-review.md`: Record project-specific review priorities, required checks, rules, reporting conventions, and allowed exceptions.

## Documentation Maintenance Rules

- If code changes affect a document listed above, update that document in the same task unless its document id is listed as skipped for this project.
- Keep each document focused on its own responsibility. Prefer links over duplicated content.
- Keep documentation concise and evidence-based. Do not invent missing details.
- Use `Unknown` for facts that are not yet verified.

## Searching Local Workspace Files

`.ai-local/` is intentionally excluded through `.git/info/exclude`, so file pickers may not discover it. Use explicit paths or `rg --hidden --no-ignore` when searching local-only files.
# <<< aiproj managed instructions

## Contributing to Local Mock RTSP

- Start with the [README](README.md). `main.py` starts the simulator, `src/` contains the streaming and Web application code, `src/templates/index.html` holds the monitoring page, `videos/` holds sample clips, and `tools/` contains the RTSP probe. See [architecture](project-docs/02-architecture.md) for module responsibilities.
- Use `uv sync` and `uv run python main.py` for local development. See [environment setup](project-docs/08-environments.md) for prerequisites and [testing](project-docs/06-testing-strategy.md) for the smoke checks and probe command.
- Follow the [coding conventions](project-docs/05-code-style.md) and use the [review guidance](project-docs/10-code-review.md) for commit subjects and pull requests.
