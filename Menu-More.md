# Main menu: More

**Tile on home grid:** **More** (left column, third row)

## What this menu is

The **More** tile opens a **small grid** (two columns) for **IR Remote**, **RFID/NFC**, and **GPS**, plus **Main Menu** to return to the home grid. Choosing **IR Remote**, **RFID/NFC**, or **GPS** opens a **nested list submenu** for that family (firmware `other_layer` in `ESP32-DIV.ino`).

## How to open it

1. Highlight **More** on the main menu.
2. Press **Select** (or tap).
3. Tap or select **IR Remote**, **RFID/NFC**, or **GPS** to enter its submenu.
4. Use **Back to Main Menu** (inside IR / RFID / GPS) to return to the **More** grid, then **Main Menu** to return home.

## More home grid

| Item | Next step |
|------|-----------|
| **IR Remote** | List: Record, Saved Profile, Universal Controller, Back |
| **RFID/NFC** | List: Card Reader, Clone, Erase, Dump, and more. See [RFID NFC Overview](https://github.com/cifertech/ESP32-DIV/wiki/RFID-NFC-Overview). |
| **GPS** | List: Wardriver, Satellite Scanner, Back |
| **Main Menu** | Returns to the **8-tile** home grid |

## Feature wiki links

### IR Remote

| Item | Wiki |
|------|------|
| Record | [IR Remote Record](https://github.com/cifertech/ESP32-DIV/wiki/IR-Remote-Record) |
| Saved Profile | [IR Remote Saved Profiles](https://github.com/cifertech/ESP32-DIV/wiki/IR-Remote-Saved-Profiles) |
| Universal Controller | [IR Remote Universal Controller](https://github.com/cifertech/ESP32-DIV/wiki/IR-Remote-Universal-Controller) |

### RFID / NFC

Start with **[RFID NFC Overview](https://github.com/cifertech/ESP32-DIV/wiki/RFID-NFC-Overview)** (PN532 SPI, library, SD session note). For every RFID sub-page, open **[Home](https://github.com/cifertech/ESP32-DIV/wiki/Home)** and use the RFID table there.

### GPS

| Item | Wiki |
|------|------|
| Wardriver | [GPS Wardriver](https://github.com/cifertech/ESP32-DIV/wiki/GPS-Wardriver) |
| Satellite Scanner | [GPS Satellite Scanner](https://github.com/cifertech/ESP32-DIV/wiki/GPS-Satellite-Scanner) |

## See also

- [Navigation and controls](https://github.com/cifertech/ESP32-DIV/wiki/Navigation-and-controls)
- [Home](https://github.com/cifertech/ESP32-DIV/wiki/Home)
