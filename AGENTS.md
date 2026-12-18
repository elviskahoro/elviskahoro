# Dotfiles

## VS Code Config Sync

When asked to sync, update, or fix VS Code/editor settings or keybindings (for Cursor, Positron, or VSCodium), follow the skill defined in `.agents/skills/sync-configs-for-ides-like-vscode/SKILL.md`.

Key points:
- **Never edit `vscode/generated/` files directly** — they are composed outputs
- Source of truth is `vscode/generic/` (shared) + `vscode/<editor>/` (overrides)
- After editing source files, run `./vscode/compose.sh <editor|all> [--link]` to regenerate
- Editors symlink `~/Library/Application Support/<Editor>/User/` to `vscode/generated/<editor>/`
- To pull changes the user made in-editor back into source files, read the full skill for the diff/classify/apply workflow

## Working issues and labels

GitHub issues carry labels that say whether an agent may work them. gh-dash hides issues labeled `status::*` and `gas-city`, so label hygiene decides what humans see.

| Label | Meaning |
| --- | --- |
| `status::in_progress` | Claimed and being worked on by an agent. Do not pick up. |
| `status::blocked` | Waiting on another issue in this repo ("blocked by #N"). |
| `status::blocked-external` | Waiting on something outside the repo (another repo, upstream, a vendor). |
| `status::deferred` | Parked on purpose; revisit date is in a comment. |
| `needs-human` | A person must decide. Agents must not pick up. |
| `gas-city` | Routed to Gas City. Conductor dispatch must not pick up. |
| `stale-claim` | Claim has no recent heartbeat; reclaimable. |

**Picking up:** never pick up an issue labeled `needs-human`, `status::in_progress`, `status::blocked`, `status::blocked-external`, `status::deferred`, or `gas-city`. An issue labeled `stale-claim` may be reclaimed: claim it again and comment that you took over.

**Claiming (required before any work):**
1. Add `status::in_progress`, assign yourself, and leave a one-line "starting" comment.
2. If `status::in_progress` is already present, stop. Two agents must never work one issue.
3. Re-read the labels right after claiming. If another agent claimed at the same moment, back off.
4. On long-running work, comment periodically so the claim does not become a `stale-claim`.

**Releasing:**
- Done: put `Closes #N` in the PR body and remove `status::in_progress` once the PR is open. Merging the PR closes the issue.
- Abandoned or failed: remove `status::in_progress` and comment what happened and what remains. Never leave a dead claim.
- Needs a decision you cannot make: remove `status::in_progress`, add `needs-human`, and comment the exact question. Do not guess. Never remove `needs-human` yourself.

**Blocked and deferred:**
- Blocked by another issue in this repo: add `status::blocked`, comment "blocked by #N", and release the claim.
- Blocked by something outside the repo: add `status::blocked-external`, comment what you are waiting on, and release the claim.
- Never set `status::deferred` yourself. Only a human parks work.

## Issue claims
Before starting work on an issue, follow
https://github.com/elviskahoro/oss-hq/blob/main/AGENT-LABELS.md
