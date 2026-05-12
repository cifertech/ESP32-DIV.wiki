# IR Remote: Record

**Menu path:** More → **IR Remote** → **Record**

## What it does

Captures **infrared** remote bursts (timing + carrier) via the **IR receiver** pin so you can visualize, replay, or save them to SD.

## Hardware

Defaults in `shared.h`: **`IR_RX_PIN`**, **`IR_TX_PIN`**, **`IR_DEFAULT_KHZ`** (often 38 kHz). Aim the remote at the receiver module.

## How to use

1. Open **More** → **IR Remote** → **Record**.
2. Follow prompts to **learn** a button press.
3. **Save** to SD if the UI offers naming / storage.
4. Exit via status bar / back.

## Tips

If replay fails, wrong **carrier frequency** is a common cause—adjust when the UI allows.

---

[← IR Remote](Home#infrared-ir) · [Home](Home)
