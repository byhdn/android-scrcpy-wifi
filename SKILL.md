---
name: android-scrcpy-wifi
description: Install, repair, and extend Android ADB Wi-Fi and scrcpy/ScrcpyGUI workflows on Linux. Use when connecting any Android device over Wi-Fi without USB, pairing or reconnecting adb pair/connect sessions, diagnosing mDNS or LAN failures, verifying scrcpy CLI control, fixing ScrcpyGUI bugs, or adding behavior requested by the user.
---

# Android Scrcpy Wi-Fi

## Overview

Use this skill to control Android devices over local Wi-Fi with `adb` and `scrcpy`, then repair or extend ScrcpyGUI when the UI, state, or shortcuts drift from the live device connection.

## Core Rules

- Stay on Wi-Fi/ADB Wi-Fi flows only.
- Never ask for or store pairing codes in files, logs, or transcripts.
- Prefer local network diagnosis over assumptions about Internet access.
- Verify `adb devices -l`, `adb shell getprop`, and a direct `scrcpy` CLI test before changing GUI behavior.
- If ScrcpyGUI and CLI disagree, trust the CLI and fix GUI state or wiring.

## Workflow

1. Preflight the machine.
- Check `adb`, `scrcpy`, `git`, `curl`, `jq`, and `wget`.
- Install only missing Debian packages.
- Confirm the PC and phone are on the same LAN and subnet.

2. Connect the phone over ADB Wi-Fi.
- Prefer `adb devices -l` first if a device is already connected.
- If needed, use `adb pair` then `adb connect`.
- Recheck `adb devices -l` after every change.
- If mDNS is empty, use the phone IP and the current port manually.

3. Validate control.
- Run `adb shell getprop ro.product.model`, `ro.product.manufacturer`, and Android version.
- Run a small `scrcpy` CLI test.
- If the screen mirrors but input feels wrong, inspect mouse/keyboard mode and focus behavior.

4. Fix ScrcpyGUI when needed.
- Update the Tauri/Rust bridge and the React UI together.
- Keep “seamless” as the safe default when the user wants Debian usable while Android is controlled.
- Add explicit escape paths back to Debian when HID or capture modes can trap input.
- Rebuild and retest both backend and frontend after each change.

5. Add user-requested options.
- Only add a new option when it maps to a real `scrcpy`/ADB behavior or a clearly defined GUI behavior.
- Keep the default safe and reversible.
- Document the new option in the skill references so future runs behave consistently.

## Provider Selection

Read the provider-specific playbook that matches the current agent:

- [Codex playbook](references/providers/codex/workflow.md)
- [Claude playbook](references/providers/claude/workflow.md)
- [Gemini playbook](references/providers/gemini/workflow.md)
- [Any AI playbook](references/providers/any-ai/workflow.md)

If the provider is unknown, use the Any AI playbook.

## Validation Loop

- Rebuild after code changes.
- Run the smallest meaningful test that proves the fix.
- If the GUI still fails while CLI works, keep the CLI path operational and fix the GUI separately.
- Update the references when you discover a reusable failure pattern or a new reliable option.
