# Bluetooth: BLE Rubber Ducky

**Menu path:** Bluetooth → **BLE Rubber Ducky**

## What it does

Acts as a **BLE HID keyboard** and runs **script files from the SD card** (Ducky-style payloads). On a clean exit, keys are released and advertising typically stops (per project behavior).

## SD card layout

Scripts live under:

```text
/ducky/
```

Place `.txt` (or extensions your build lists) in that folder. The UI browses this directory when SD is mounted.

## How to use

1. Format SD as **FAT** and create `/ducky/`.
2. Copy a small test script; insert SD; power on.
3. Open **Bluetooth** → **BLE Rubber Ducky**, pick the script.
4. Put the **target PC** in a text field **you control**; run the payload.
5. **Exit** the feature from the UI so HID disconnects cleanly.

## See also

Firmware: `ducky.cpp` (namespace `Ducky`).

---

[← Bluetooth tools](Home#bluetooth-tools) · [Home](Home)
