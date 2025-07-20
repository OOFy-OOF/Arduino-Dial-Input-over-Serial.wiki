## 📌 Overview
The input device uses:
- **1 Potentiometer** for character selection
- **3 Buttons** for mode control and actions
- **4 Character Modes** (letters, numbers, symbols)
- **Advanced input detection** (double-press, long-press)

## 🛠 Hardware Setup
| Component | Pin | Notes |
|-----------|-----|-------|
| Potentiometer | A0 | 10kΩ recommended |
| Mode Button | 10 | INPUT_PULLUP |
| Confirm Button | 11 | INPUT_PULLUP |
| ESC Button | 12 | INPUT_PULLUP |

## 🔢 Character Modes
### 📜 List of characters
```cpp
const char* modes[] = {
  "abcdefghijklmnopqrstuvwxyz",  // Mode 0
  "ABCDEFGHIJKLMNOPQRSTUVWXYZ",  // Mode 1 
  "0123456789$%#@&",             // Mode 2
  ".,!?;:'\"-()/\\ "             // Mode 3
};
```

## 🎮 Complete Control Reference

### 🔄 Mode Button (Pin 10)
| Action | Effect | Technical Details |
|--------|--------|-------------------|
| Single Press | Cycles modes (0→1→2→3→0) | `currentMode = (currentMode + 1) % 4` |
| Double Press | Sends "Enter" | `if (millis() - lastModePressTime < 500ms)` |
| Long Press (300ms+) | Toggles CapsLock (Modes 0/1) | `capsLock = !capsLock` |

### ✅ Confirm Button (Pin 11)
| Action | Effect |
|--------|--------|
| Short Press | Prints selected character |
| Long Press (300ms+) | Prints space character |

### ⏮ ESC Button (Pin 12)
| Action | Effect |
|--------|--------|
| Short Press | "ESC" command |
| Long Press (300ms+) | "Backspace" command |

## 📟 Serial Output Examples
```plaintext
Selected: [a] | Mode: Lowercase Letters
Confirmed: b
Caps Lock: ON
Backspace
Enter
Space inserted
```

## ⚙️ Configuration Constants
```cpp
const int holdDelay = 300;       // Long-press threshold (ms)
const int doublePressDelay = 500; // Double-press window (ms)
const int potRange = 670;        // Potentiometer range (0-potRange)
```

## 🔄 Mode Transition Logic
```mermaid
graph TD
    A[Lowercase] -->|Single Press| B[Uppercase]
    B -->|Single Press| C[Numbers/Symbols]
    C -->|Single Press| D[Punctuation]
    D -->|Single Press| A
    A <-->|Long Press| B
```

## 🚦 Status Tracking
The system tracks:
- `currentMode` (0-3)
- `capsLock` (boolean)
- `selectedCharIndex` (0 to strlen(currentMode)-1)
- `lastPrintedCharIndex` (for change detection)
- `lastPrintedMode` (for change detection)

## 🕹 Usage Example
1. Rotate dial to 'A'
2. Short-press Confirm → "Confirmed: A"
3. Long-press Mode → "Caps Lock: ON"
4. Double-press Mode → "Enter"
5. Long-press ESC → "Backspace"

## ⚠️ More Troubleshooting
| Issue | Solution |
|-------|----------|
| Characters skipping | Check potentiometer wiring |
| Buttons not responding | Verify INPUT_PULLUP enabled |
| Serial output lag | Reduce loop() delay (currently 100ms) |
| Incorrect mode changes | Calibrate holdDelay (300ms) |

Refer to [README](https://github.com/OOFy-OOF/Arduino-Dial-Input-over-Serial/blob/main/README.md#troubleshooting) for basic problems.

---

📁 **See also**: [Main Repository](https://github.com/OOFy-OOF/Arduino-Dial-Input-over-Serial) | [Schematic Diagram](https://private-user-images.githubusercontent.com/94451145/468368420-8c8105c4-b208-4480-bcf9-43ddcfb9c58d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTMwMDYyNzQsIm5iZiI6MTc1MzAwNTk3NCwicGF0aCI6Ii85NDQ1MTE0NS80NjgzNjg0MjAtOGM4MTA1YzQtYjIwOC00NDgwLWJjZjktNDNkZGNmYjljNThkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA3MjAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNzIwVDEwMDYxNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTEwNmFiMzM1MTIyNTk2NjI4MzY2ODJiNmZiZTViOGZlYTE4ZGQ4YWE1YzQ5NjUzZWRkMzNjOWVmYmVmYjEwN2ImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.W6tvgnkhFTLKLnTqSoYYmRRUSLJr3LIDOmccqM-wyiQ)