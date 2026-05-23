# Any AI Playbook

## Universal Rules

- Use the same LAN/Wi-Fi for the computer and phone.
- Prefer ADB Wi-Fi over USB.
- Never store pairing codes.
- Trust `adb devices -l` and `scrcpy` CLI over stale GUI state.
- Keep a clear escape path back to the desktop.

## Portable Workflow

1. Check the machine tools.
2. Pair the phone.
3. Connect the phone.
4. Verify properties.
5. Test `scrcpy` CLI.
6. Repair GUI integration only after CLI works.
7. Add requested options only if they map to real behavior.

## Common Portability Notes

- Do not assume provider-specific tools exist.
- Keep explanations short and stepwise.
- Preserve secrets and pairing data.
- Prefer reversible changes and a fast test loop.
