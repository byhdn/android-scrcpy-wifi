# Claude Playbook

## How to Work

- Favor concise diagnosis and a minimal corrective patch.
- Preserve user-facing intent and do not drift into unrelated refactors.
- Explain the exact failure mode before proposing a fix.

## Good Defaults

- Use the live device state as source of truth.
- Treat local ADB Wi-Fi as the primary path.
- If a GUI control can trap input, add an obvious release action.
- Keep the fix reversible and easy to test.
