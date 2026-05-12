# Bluetooth: BLE Spoofer

**Menu path:** Bluetooth → **BLE Spoofer**

## What it does

Broadcasts **custom BLE advertisements** (device name, service UUIDs, manufacturer data—fields exposed in the UI) so nearby scanners see **fake peripherals**.

## How to use

1. Open **Bluetooth** → **BLE Spoofer**.
2. Edit payload fields per screen.
3. Enable advertising; verify with **nRF Connect** (or similar) on a phone **you own**.
4. Disable / exit when finished.

## Tips

Advertising intervals affect discoverability vs. power draw (`BLE_ADV_INTERVAL_MS` in `shared.h`).

---

[← Bluetooth tools](Home#bluetooth-tools) · [Home](Home)
