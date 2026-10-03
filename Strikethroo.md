# Strikethroo: plan-first AI task management

This project uses [Strikethroo](https://github.com/e0ipso/strikethroo) ([docs](https://strikethroo.canpicasoft.com), [npm](https://www.npmjs.com/package/strikethroo)) for larger pieces of AI-assisted work. You don't ask the assistant to write code straight away. Instead, the work goes through stages you can review:

**plan → (refine) → tasks + blueprint → execute (one commit per phase) → optional code review**

The idea is that fixing a plan costs one sentence, while fixing a finished diff costs a review cycle. Use it for features and refactors that touch several files. For small fixes, just ask Claude directly.

This repo is set up for **Claude Code** (strikethroo 4.1.0, skills installed at project level).

## What's in the repo

| Path | Purpose | Committed? |
|------|---------|-----------|
| `.ai/strikethroo/plans/` | Active plans, each with its `tasks/` and blueprint | Yes |
| `.ai/strikethroo/archive/` | Completed plans (moved here after execution) | Yes |
| `.ai/strikethroo/config/STRIKETHROO.md` | Shared rules every step reads | Yes |
| `.ai/strikethroo/config/hooks/` | Plain-markdown instructions that run at each stage (pre-plan, post-phase, code review, …) | Yes |
| `.ai/strikethroo/config/templates/` | Structure of plans, tasks, blueprints and summaries | Yes |
| `.ai/strikethroo/config/config.yaml` | Local harness flags and model routing | **No** (per developer) |
| `.claude/skills/st-*` | The `/st-*` slash commands | Yes |
| `.claude/agents/plan-creator.md` | Sub-agent used to write plans | Yes |
| `skills-lock.json` | Pins the installed skill versions | Yes |

## Requirements

- Node.js 22 or newer on the host (not inside DDEV)
- Claude Code (VS Code extension or CLI)

## Setting up a fresh clone

The skills and config are committed, so you don't need to install anything. Check the workspace with:

```bash
npx strikethroo validate
```

If the `.claude/skills/st-*` folders are ever missing, restore them from the lock file:

```bash
npx skills experimental_install
```

## How to use it

Run these inside a Claude Code session. Plans are numbered (`01`, `02`, …), and later steps take that **plan ID**.

### 1. Create a plan

```
/st-create-plan Add a "Featured article" boolean field to the Article content type and show featured articles in a block on the front page
```

The assistant may ask clarifying questions first. It then writes `.ai/strikethroo/plans/<id>--<name>/plan-<id>--<name>.md`. The plan covers what to build and why, its scope and its risks, but not how to code it.

**Read the plan.** This is the cheapest point to change direction.

### 2. Refine the plan (optional, repeatable)

```
/st-refine-plan 01 Drop the block. Use a view with a featured filter instead.
```

You can also edit the plan file directly.

### 3. Generate tasks

```
/st-generate-tasks 01
```

This splits the plan into small, single-purpose task files under `tasks/`, maps their dependencies, and writes an **execution blueprint** that groups tasks into phases. Review the tasks and blueprint, and edit or delete anything you don't want.

### 4. Execute

```
/st-execute-blueprint 01
```

What to expect:

- **Start with a clean working tree.** Only changes inside `.ai/strikethroo/` are allowed. Commit or stash everything else first.
- It may create a feature branch for the plan.
- Tasks run phase by phase, and each phase ends with its own conventional commit.
- When everything passes, the plan folder moves to `.ai/strikethroo/archive/`.

To run just one task instead of the whole blueprint:

```
/st-execute-task 01 3
```

### All at once

```
/st-full-workflow <describe the work>
```

This runs plan → tasks → execute without stopping for review. Only use it for low-risk, well-understood work.

### Dashboard

```bash
npx strikethroo serve        # http://127.0.0.1:4317
```

This opens a local web app for browsing plans, tasks and their status, and for editing config. Keep in mind that saving config from the web UI rewrites `config.yaml` and drops its comments.

## Tailoring it to this Drupal project

Every stage reads these files, so put project knowledge here and the assistant follows it in every plan:

- `.ai/strikethroo/config/STRIKETHROO.md`: add Drupal and DDEV conventions. For example: run commands through DDEV (`ddev drush …`, `ddev composer …`), never edit `web/core/` or `web/modules/contrib/`, put custom code in `web/modules/custom/`, and export configuration with `ddev drush cex`.
- `.ai/strikethroo/config/hooks/PRE_PLAN.md` and `POST_PHASE.md`: add checks such as `ddev drush cr`, PHPCS (Drupal standard), or PHPUnit runs.
- `.ai/strikethroo/config/templates/PLAN_TEMPLATE.md`: add sections you always want, such as "Config changes to export" or "Update hooks".

## Code review gate

When a blueprint finishes, Strikethroo can have a **different** AI assistant (for example Codex or Cursor) review the full diff against the plan. The reviewer only reports findings, and nothing gets applied automatically.

- It needs a second assistant CLI to be installed. With only Claude available, expect the gate to be skipped. The skip is recorded in the execution summary.
- To turn the gate off on purpose, empty `.ai/strikethroo/config/hooks/CODE_REVIEW.md`.

## Permissions and safety

`config.yaml` is local to each developer and is not committed. Its defaults pass permission-bypass flags (for example `--dangerously-skip-permissions` for Claude) whenever Strikethroo launches an assistant CLI as a separate process, such as the review gate or routed tasks. Running tasks on a different assistant is **off** by default (`allow_external_harness_execution: false`). Read `config.yaml` before you turn anything on there.

## Updating

```bash
npx strikethroo@latest update   # refreshes the workspace and the installed st-* skills
npx strikethroo validate
```

Commit the resulting changes after reviewing them with `git diff`.

## Works with kenkeep

`.kkignore` already excludes `.ai/strikethroo/`, so plans and tasks don't end up in the [[kenkeep knowledge base|Kenkeep:-AI-knowledge-base]]. If a plan uncovers a lasting convention, record it with `/kk-add`.
