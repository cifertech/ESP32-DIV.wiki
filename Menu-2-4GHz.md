# Main menu: 2.4GHz

**Tile on home grid:** **2.4GHz** (left column, second row)

## What this menu is

Tools that use the **NRF24L01** hardware on the shield: **wideband-style scanning** and **protocol disruption** ("Proto Kill") in the 2.4 GHz ISM band.

## How to open it

1. Highlight **2.4GHz** on the main menu.
2. Press **Select** (or tap).
3. Choose **Scanner** or **Proto Kill** from the short list.

## Submenu items

| Order | Item | Wiki |
|-------|------|------|
| 1 | Scanner | [2.4GHz Scanner](https://github.com/cifertech/ESP32-DIV/wiki/2-4GHz-Scanner) |
| 2 | Proto Kill | [2.4GHz Proto Kill](https://github.com/cifertech/ESP32-DIV/wiki/2-4GHz-Protokill) |
| 3 | Back to Main Menu | Returns to the home grid |

## Hardware

Antennas and **CE/CSN** wiring for multiple NRF24 modules are defined in firmware `shared.h` (`CE_PIN_*`, `CSN_PIN_*`).

## See also

- [Navigation and controls](https://github.com/cifertech/ESP32-DIV/wiki/Navigation-and-controls)
- [Home](https://github.com/cifertech/ESP32-DIV/wiki/Home)
