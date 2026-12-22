# Agent Instructions

## 1. Repository Purpose

This repository contains the source package for an Agent Skill that converts Figma designs into accurate static HTML, CSS, and JavaScript implementations without frameworks.

The skill is maintained as a single package in the `figma-to-vanilla/` directory. `figma-to-vanilla/SKILL.md` is its entry point, `figma-to-vanilla/references/` contains supporting instructions, and `figma-to-vanilla/scripts/` provides development and validation tooling.

These instructions govern work on the repository itself. When performing Figma-to-web tasks, follow `figma-to-vanilla/SKILL.md` and the relevant files in `figma-to-vanilla/references/`.

## 2. Repository Structure

```text
├── .github/
│   └── workflows/
│       └── release.yml       # GitHub Actions workflow for automated releases
├── figma-to-vanilla/
│   ├── references/            # Task-specific instructions and technical references
│   ├── scripts/               # Preflight and validation tooling
│   │   ├── preflight.mjs      # Node.js preflight script
│   │   ├── preflight.py       # Python preflight script
│   │   └── preflight.sh       # Shell preflight script
│   └── SKILL.md               # Skill entry point and core methodology
├── .gitignore                 # Ignored files and directories
├── AGENTS.md                  # Instructions for repository maintenance and development
├── CLAUDE.md                  # Imports AGENTS.md for Claude Code
├── LICENSE                    # Repository license
└── README.md                  # User-facing documentation and installation guide
```

The `figma-to-vanilla/` directory is the canonical skill package. Keep this structure and its descriptions consistent with the actual repository contents. Do not create additional skill packages, mirrors, or duplicate variants for different agents without explicit user approval.

## 3. Instruction Layers

- `AGENTS.md` — rules for an AI agent working on this repository: its structure, documentation, validation, and Git workflow.
- `CLAUDE.md` — contains a single import of `AGENTS.md`.
- `figma-to-vanilla/SKILL.md` and `figma-to-vanilla/references/` — the methodology for implementing, adapting, and verifying websites based on Figma designs.

When implementing websites from Figma designs, follow `figma-to-vanilla/SKILL.md` and the relevant files in `figma-to-vanilla/references/`. This document does not reproduce the skill's methodology and must not be used as a substitute for it. Repository maintenance, documentation, testing, and skill development follow `AGENTS.md`.

## 4. Repository Structure and Skill Integrity

- The skill exists once, in the `figma-to-vanilla/` directory. Do not create additional packaged copies, mirrors, or duplicate variants for different agents.
- Keep relative links in `figma-to-vanilla/SKILL.md` to `references/` and `scripts/` valid. When adding, moving, or renaming a file, update every reference and verify the links.
- Documentation and configuration must match the actual repository structure. Do not leave stale paths, outdated descriptions, or references to directories that no longer exist.
- Keep `README.md`, `AGENTS.md`, and `SKILL.md` consistent with their respective purposes and with the actual repository structure. Each file is authoritative only for its own area of responsibility.
- Changes to `SKILL.md` and `references/` must preserve the skill's methodology and functionality. Prefer additive edits; do not rewrite working rules, change package architecture, or add new features without explicit user approval.

## 5. General Rules

All rules specified here are mandatory and must be followed by the AI agent.

Do not rewrite, simplify, or replace existing project rules with your own assumptions.

Do not change the project structure unless necessary.

Do not create files, directories, or other documents that are not provided for by existing project rules or explicitly requested by the user.

If an existing project rule conflicts with the AI agent's own assumption, the project rule takes priority.

## 6. Editing and Minimal Changes

Change only the necessary lines.

Do not rewrite an entire file for a minor change.

Do not refactor adjacent code unless necessary.

Preserve the existing correct implementation and change only what is necessary for the current task.

Minimal changes are the default, not a limit on scope: a complex repository task may legitimately require several steps or passes. Split it when that improves clarity or verification, and keep each step reviewable.

Do not introduce refactoring, renaming, or reformatting of unrelated code as part of a task.

## 7. Preserving User Changes

Changes made by the user to any repository file — HTML, CSS, JS, documentation, or configuration — are intentional and must be preserved.

Do not revert, overwrite, refactor, or "fix" user changes without the user's explicit instruction.

When making new changes, account for existing manual edits and apply changes on top of them.

If a user change conflicts with the current task or project rules, do not remove it automatically.

First determine the impact of the conflict and, if necessary, inform the user.

## 8. Verification and Validation

- Before making structural changes, study the existing architecture and the affected files.
- After changes, check the affected files in full or in the relevant sections, and verify that paths, links, and instruction references still resolve.
- Run the repository's available checks — preflight, validators, tests, linters — when the task affects the relevant area. Do not claim a check passed unless it was actually run.
- Documentation changes must be verified against the real repository state: no dead links, no outdated descriptions, no references to removed files.
- If a check reveals a conflict, resolve it before reporting completion or report it explicitly.
- Do not run unrelated checks or perform a full repository audit for a narrowly scoped change unless necessary.

## 9. Git and GitHub

- Do not commit, push, publish, merge, open a pull request, or make any other GitHub or remote change without the user's explicit permission.
- Do not make changes directly on `main` branch. Do not switch branches in the local repository without the user's explicit permission.
- Ordinary local read operations and non-destructive inspection are always allowed.

## 10. Upstream Synchronization and Contribution

This repository is maintained independently from its author's upstream repository: https://github.com/andrewalexeich/figma-to-vanilla.

The upstream may evolve independently. Repository maintenance must account for two things:
- Local work may be based on outdated upstream instructions.
- Useful findings from development may need to be contributed back to the upstream repository.

### Sync Check Before Repository Work

Before making changes to the skill itself, and again when repository work spans several days, check whether the upstream has changed.

#### Read the Recorded Base

The upstream revision this repository was last reconciled with is recorded in the frontmatter of `figma-to-vanilla/SKILL.md`:

```yaml
metadata:
  upstream: "https://github.com/andrewalexeich/figma-to-vanilla"
  upstream_commit: "<sha>"
  upstream_checked: "<YYYY-MM-DD>"
```

If these fields are missing, the base is unknown. Reconcile the local skill copy with upstream before making changes to `SKILL.md`, `references/`, or `scripts/`.

The repository maintains one canonical skill tree in `figma-to-vanilla/`:
- `figma-to-vanilla/SKILL.md` — the skill entry point.
- `figma-to-vanilla/references/` — task-specific instructions.
- `figma-to-vanilla/scripts/` — supporting tooling.

#### Check the Upstream Head

```bash
git ls-remote https://github.com/andrewalexeich/figma-to-vanilla.git refs/heads/main
```

If the returned commit matches `upstream_commit`, the recorded upstream base is current. Local changes must still be preserved.

If it differs, inspect the changes before deciding whether to update.

#### Inspect Upstream Changes

The skill is stored in the `figma-to-vanilla/` directory of the upstream repository. The commands below assume this layout.

```bash
git clone -q https://github.com/andrewalexeich/figma-to-vanilla.git /tmp/f2v-upstream
git -C /tmp/f2v-upstream log --oneline <recorded-sha>..origin/main -- figma-to-vanilla/SKILL.md figma-to-vanilla/references/ figma-to-vanilla/scripts/
git -C /tmp/f2v-upstream diff --stat <recorded-sha>..origin/main -- figma-to-vanilla/SKILL.md figma-to-vanilla/references/ figma-to-vanilla/scripts/
```

Inspect the changed files and relevant diffs before deciding whether to reconcile.

Changes limited to `README.md`, `.github/`, or repository tooling do not necessarily affect skill instructions. Record the new commit and date if no skill rules need reconciliation.

If `SKILL.md` or reference content changed, inspect the actual diffs and summarize:
- affected file and section;
- what the upstream change adds or modifies;
- whether it conflicts with local instructions.

#### Choose How to Reconcile

Never overwrite local changes silently. Present the available options and let the user decide:

| Option | Behavior |
|---|---|
| **merge** (default) | Apply relevant upstream changes while preserving local wording and local-only files. |
| **replace** | Use the upstream file as-is, only when the local file contains no independent changes. |
| **skip** | Continue with the current local copy and report the upstream differences. |

After a merge or replacement, update `upstream_commit` and `upstream_checked` in the `SKILL.md` frontmatter and report the new base.

If the user chooses to skip, report the base used and the newer upstream commits affecting the relevant files.

#### Rules

- Do not begin repository implementation when the upstream base is unknown.
- State the base commit in the first status update for repository maintenance work.
- Keep upstream synchronization separate from the requested repository changes.
- If upstream has changed while local files contain uncommitted edits, report the conflict before proceeding.

### Contribution Check After Repository Work

At the end of repository work, identify findings that could improve the upstream skill but are not already covered by its instructions.

Examples include:
- Figma properties that browsers resolve differently, such as `line-height: normal`, transformed fills, or text-node fill overrides.
- Verification methods that provide measurable results beyond visual inspection.
- Tool behavior that affects implementation, such as Desktop Bridge interruptions, headless scrolling, or export scale.
- Motion decisions that required revision after visual review.

Before proposing a contribution, compare the findings with the current upstream `main`. Do not propose rules that upstream already covers.

If a useful finding exists, offer to prepare a Pull Request. Never create or submit one without the user's approval.

The proposal must identify the target files and briefly explain the value of each change. Also offer a contribution when repository work reveals that an existing upstream rule is incorrect or outdated.

### Preparing a Pull Request

When the user approves a contribution:

1. Create a separate working copy from the current upstream `main`, not from the local repository:

```bash
git clone -q https://github.com/andrewalexeich/figma-to-vanilla.git /tmp/f2v-pr
git -C /tmp/f2v-pr switch -c docs/<topic>
```

2. Port only the new or corrected rule blocks. Keep skill-rule content additive: do not restructure, renumber, or rewrite unrelated skill rules. Structural corrections that intentionally move/remove files or update documentation are allowed; state the exception and scope in the PR.

3. Preserve the single canonical skill tree in `figma-to-vanilla/`:
   - `figma-to-vanilla/SKILL.md`
   - `figma-to-vanilla/references/`
   - `figma-to-vanilla/scripts/`

   Do not introduce duplicate or agent-specific copies.

4. Document the contribution in the PR description under `## What This PR Changes`. Include a table with `file`, `added`, and `why`, together with measurements or evidence supporting the proposed rules.

5. Verify the changes before pushing:
   - `git diff --stat` shows additions only, unless a correction explicitly requires removing outdated content.
   - `git status` contains no unrelated files.
   - New headings are unique within their files.
   - The `figma-to-vanilla/` skill tree is intact, with no nested copies.

6. Push the branch to the user's fork and open the PR against upstream `main`:

```bash
git push -q https://github.com/<user>/figma-to-vanilla.git HEAD:docs/<topic>
gh pr create --repo andrewalexeich/figma-to-vanilla --base main \
  --head <user>:docs/<topic> --title "<scope>" --body-file <body.md>
```

7. Report the PR URL and verify its state:
   - `OPEN` or `CLOSED`;
   - mergeability;
   - number of changed files;
   - additions and deletions.

Do not report a PR as successfully created without verifying its actual state.

### When a Pull Request Is Declined or Closed

Keep the branch. A closed PR does not mean its branch should be deleted.

If the author later incorporates similar changes independently:
- Compare the upstream implementation with the original contribution.
- Identify what is still missing.
- Propose only the remaining differences.
- Do not reopen or resubmit an identical diff.

A closed PR remains a record of the proposed work and its evidence.