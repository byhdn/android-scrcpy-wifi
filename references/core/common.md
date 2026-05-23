# Common Android ADB Wi-Fi Pattern

## Table of Contents

- Preflight
- Pairing and connection
- Validation
- ScrcpyGUI repair
- Common failure modes

## Preflight

- Confirm the target machine has `adb`, `scrcpy`, `git`, `curl`, `jq`, and `wget`.
- Install only what is missing.
- Confirm the phone and computer are on the same Wi-Fi/LAN subnet.
- Do not rely on Internet access for local ADB Wi-Fi control.

## Pairing and Connection

- Use `adb devices -l` first.
- If no device is connected, use `adb pair <PAIR_IP:PORT>` and then `adb connect <CONNECT_IP:PORT>`.
- Do not store or echo pairing codes.
- Re-run `adb devices -l` after every attempt.

## Validation

- Verify `adb shell getprop ro.product.model`.
- Verify `adb shell getprop ro.product.manufacturer`.
- Verify `adb shell getprop ro.build.version.release`.
- Verify `adb shell wm size`.
- Run `scrcpy --serial <SERIAL>` before changing GUI code.

## ScrcpyGUI Repair

- If the GUI does not show the device but CLI works, fix GUI state synchronization first.
- If input capture traps local input, add an explicit escape path back to Debian.
- If the cursor behavior is wrong, inspect the mouse mode and the scrcpy flags being built.
- Rebuild both frontend and backend after the fix.

## Common Failure Modes

- `device offline`: reconnect ADB and recheck the current port.
- `failed to authenticate`: pairing code expired or wrong port.
- `connection refused`: wrong IP, wrong port, or the phone is not on the same LAN.
- `mdns services` empty: use manual IP/port instead of discovery.
- GUI stale state: restart the GUI after reconnecting the device.
