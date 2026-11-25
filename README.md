# claude-config

Status: Portable rules and templates ready. Install on each machine by hand (steps below).

Shared Claude Code config that holds no employer or machine details. Each machine keeps its own `~/.claude/CLAUDE.md` for local facts and pulls these rules in with an import line.

## Contents

- `voice.md`: writing voice, publishing rule, and subagent rules.
- `templates/`: spec, design, readme, and handoff templates.
- `settings.example.json`: starter permissions (accept edits, template reads, read-only git and shell commands for Bash and PowerShell). Merge into `~/.claude/settings.json`; do not overwrite it. A command that changes directory and then runs something else (`Set-Location x; git status`) still prompts whatever the rules say, so use absolute paths or `git -C <path>` instead.
- `dotclaude.gitignore`: allowlist `.gitignore` for versioning `~/.claude` itself. It tracks only hand-written config and ignores transcripts, caches, and credentials.

## Install

1. Clone this repo, for example to `~/claude-config`.
2. Add this line to `~/.claude/CLAUDE.md`, with the path changed to where you cloned it:

   ```
   @~/claude-config/voice.md
   ```

3. Copy `templates/` to `~/.claude/templates/`.
4. Merge the `permissions` block from `settings.example.json` into `~/.claude/settings.json`.
5. Optional: copy `dotclaude.gitignore` to `~/.claude/.gitignore` and run `git init` in `~/.claude` for local history.

Keep this repo free of employer names, people, email addresses, and internal hostnames. Those belong in each machine's own `~/.claude/CLAUDE.md`.
