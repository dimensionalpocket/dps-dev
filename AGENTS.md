# AGENTS.md

## Working Guidelines

### Before Starting Tasks
- Read the `README.md` to get project context and progress
- When needing current date/time, run `date +%Y-%m-%d@%H:%M` for YYYY-MM-DD@HH:MM format (24-hour, no AM/PM)
- Git operations (commits, branches, merges, rebases) are NOT part of agent tasks

### Working with Plans
- Save plans in `docs/llm/plans/YYYY/MM/` directory structure
- Name files as `DD-task-name.md` (day + dash + lowercase task with dashes)
- Include implementation details: files to modify/create, code samples for new functions
- Never include git operations, changelogs, PR descriptions, version bumps, or release notes in plans
- Do not code immediately after writing plans - wait for user review/approval

### Implementing Plans
- Only start implementation after explicit user command
- During implementation, STOP and inform user if deviating from the plan in any way
- Never implement anything not explicitly mentioned in the plan

## Project Structure

- This is a Bun project. Never use `npm`, `node`, `typescript`, or `tsc` commands. Always use `bun` commands.
- Read the `README.md` for project-specific structure and requirements.
- Each external DPS app has a folder in the root directory, named after its GitHub repository. E.g., `dps-auth-api`, `dps-auth-web`, etc.
  - Inside each folder, a package.json defines the command to run the app. It will `cd` back to the parent directory then into each app folder to run the app.
  - E.g., for `dps-auth-api`, the command is `cd ../../dps-auth-api && cargo run --bin run_local_server`.
