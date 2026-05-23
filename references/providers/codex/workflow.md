# Codex Playbook

## How to Work

- Prefer precise edits with `apply_patch`.
- Read the current repo state before editing.
- Keep the conversation short and action-oriented.
- Validate with the smallest useful build/test command.

## Output Style

- State the result first.
- Mention exact file paths for every change.
- Report blockers with the concrete cause, not speculation.
- If CLI control works but GUI does not, keep CLI usable and patch GUI separately.

## Good Defaults

- Keep the safe mode as the default.
- Use explicit flags for the exact `scrcpy` behavior the UI claims.
- Add tests for mode selection, shortcut behavior, and device routing.
