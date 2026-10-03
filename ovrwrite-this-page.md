# Kenkeep: AI knowledge base

This project uses [kenkeep](https://kenkeep.canpicasoft.com/) ([GitHub](https://github.com/e0ipso/kenkeep), [npm](https://www.npmjs.com/package/kenkeep)) to keep a shared, git-reviewed knowledge base for AI coding assistants. It pulls durable facts out of past AI sessions (conventions, gotchas, things that must not be done, where things live) and stores each one as a markdown note. Every new session automatically starts with an index of those notes.

The repo is currently set up for **Claude Code** (kenkeep 1.18.0).

## What's in the repo

| Path | Purpose | Committed? |
|------|---------|-----------|
| `.ai/kenkeep/nodes/` | The knowledge notes (one markdown file per fact) | Yes |
| `.ai/kenkeep/ENTRY.md` | Small catalog injected into every session (regenerated on commit) | Yes |
| `.ai/kenkeep/GRAPH.md` | Cross-references between notes (regenerated on commit) | Yes |
| `.ai/kenkeep/config.yaml` | Kenkeep settings | Yes |
| `.ai/kenkeep/_sessions/` | Raw captured session transcripts | No (gitignored) |
| `.ai/kenkeep/_logs/`, `hooks/` | Run logs and hook scripts | No (gitignored) |
| `.claude/settings.json` | Registers kenkeep's Claude Code hooks | Yes |
| `.claude/skills/kk-*` | The `/kk-*` slash commands | Yes |
| `.kkignore` | Which docs `/kk-bootstrap` skips (gitignore syntax) | Yes |
| `AGENTS.md` | Tells non-Claude agents to read `ENTRY.md` | Yes |

## Requirements

- Node.js 22 or newer on the host (not inside DDEV)
- Claude Code. The `claude` CLI must be on your `PATH` for terminal commands such as `npx kenkeep curate`. If you only use the VS Code extension, use the `/kk-*` slash commands inside a session instead.

## Setting up a fresh clone

Nothing to install. The hooks and skills are committed. Check that everything is wired up:

```bash
npx kenkeep doctor
```

To add another assistant (for example Cursor or Codex), re-run init with a comma-separated list:

```bash
npx kenkeep init --harnesses claude,cursor
```

Supported harnesses: `claude`, `codex`, `cursor`, `opencode`, `copilot`.

## Day-to-day use

You mostly don't have to do anything. Hooks capture each session in the background, and every new session loads `ENTRY.md`.

Slash commands inside a Claude Code session:

| Command | When to use it |
|---------|---------------|
| `/kk-curate` | Turn accumulated session captures into notes. The session-start message tells you when captures are pending. It also walks you through any contradictions with existing notes. |
| `/kk-session-extract` | Capture knowledge from the session you're in now, without waiting for the batch curate. |
| `/kk-add` | Record one specific fact by hand ("remember that we never edit files under `web/core`"). |
| `/kk-bootstrap` | One-time seeding from existing docs (READMEs, ADRs). Respects `.kkignore`. |
| `/kk-migrate` | Run when `doctor` or `init` reports an outdated knowledge-base schema. |

Terminal commands:

```bash
npx kenkeep status                 # pending captures and knowledge-base stats
npx kenkeep curate                 # runs /kk-curate (needs the claude CLI)
npx kenkeep node add               # runs /kk-add (needs the claude CLI)
npx kenkeep bootstrap --from docs/ # runs /kk-bootstrap on one folder (needs the claude CLI)
npx kenkeep index rebuild          # refresh ENTRY.md/GRAPH.md after rejecting notes
npx kenkeep node sweep             # re-file misplaced notes
npx kenkeep lint                   # check notes for broken links and duplicate tags
```

## Reviewing notes

All notes go through git like normal code:

1. After curating, new or changed notes appear in `git status` under `.ai/kenkeep/nodes/`.
2. Read them with `git diff`.
3. **Accept** by committing. A pre-commit hook regenerates `ENTRY.md` and `GRAPH.md`.
4. **Reject** with `git restore <file>` (or delete a new, untracked file). If you reject notes and don't commit any other note change, run `npx kenkeep index rebuild`.

Good notes are short, durable, and project-specific: conventions, gotchas, and decisions with their reasons. Don't keep anything temporary or anything that's already obvious from the code.

## Tips

- Don't commit `_sessions/`. It holds raw transcripts and is gitignored for that reason.
- `.kkignore` already skips harness folders. Add patterns there for noisy docs you don't want bootstrapped.
- Upgrade with `npx kenkeep@latest init --harnesses claude --upgrade`. It refreshes the hooks and slash commands but keeps your `config.yaml` and local overrides. Then run `npx kenkeep doctor`.
