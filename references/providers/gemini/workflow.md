# Gemini Playbook

## How to Work

- Break the task into small verified steps.
- Prefer direct commands and clear state transitions.
- Confirm each network or device assumption with a check.

## Good Defaults

- Check subnet, device IP, and current port before retrying.
- Use `adb pair` and `adb connect` exactly once per attempt.
- If discovery is empty, do not infer the wrong network.
- Rebuild and validate after each code change.
