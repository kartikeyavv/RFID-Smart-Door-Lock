# RFID-Smart-Door-Lock
Arduino Uno based RFID smart door lock using RC522, servo motor and buzzer with automatic locking.
[README_RFID_Smart_Door_Lock_with_Push_Button.md](https://github.com/user-attachments/files/36530315/README_RFID_Smart_Door_Lock_with_Push_Button.md)

# RFID Smart Door Lock System

An Arduino Uno smart door-lock prototype with RFID authentication and an inside exit push button. An authorised RFID card/tag or the push button activates a servo motor to unlock the mechanism. The door automatically relocks after approximately 10 seconds.

## Features
- RFID access control using an MFRC522 (RC522) reader.
- Inside push button for manual exit/unlocking.
- Servo motor operates the lock mechanism.
- Buzzer audio feedback.
- Automatic relocking after approximately 10 seconds.
- Serial Monitor displays scanned RFID UIDs.

## Components
| Component | Purpose |
|---|---|
| Arduino Uno | Main controller |
| MFRC522 RFID reader | Reads RFID cards/tags |
| RFID card/tag | Authentication |
| Servo motor | Lock mechanism |
| Momentary push button | Inside exit control |
| Buzzer | Audio feedback |
| Jumper wires and USB cable | Connections and power |

## Pin Connections

### RC522 to Arduino Uno
| RC522 pin | Arduino Uno |
|---|---|
| SDA / SS | D10 |
| SCK | D13 |
| MOSI | D11 |
| MISO | D12 |
| RST | D9 |
| 3.3V | 3.3V |
| GND | GND |

### Other components
| Component | Arduino connection |
|---|---|
| Servo signal | D6 |
| Servo VCC | Suitable regulated supply for the servo |
| Servo GND | GND |
| Buzzer positive | D8 |
| Buzzer negative | GND |
| Push button terminal 1 | D2 |
| Push button terminal 2 | GND |

The push button uses `INPUT_PULLUP`, so no external pull-up resistor is required. Pressing the button connects D2 to GND (active LOW).

If the servo uses a separate power supply, connect its ground to Arduino GND. Check the servo's voltage and current requirements.

## How It Works
1. The RC522 waits for an RFID card/tag.
2. The Arduino reads its UID and compares it with the authorised UID in the sketch.
3. If the UID matches, the servo unlocks and the buzzer gives feedback.
4. The inside push button can also request unlocking without an RFID card.
5. After approximately 10 seconds, the servo returns to the locked position.
6. An unauthorised RFID card/tag is rejected.

## Software Requirements
- Arduino IDE
- MFRC522 library (install through Arduino IDE Library Manager)
- Servo library (included with the Arduino AVR core)

## Configure Your RFID UID
1. Upload the sketch with the example UID.
2. Open **Tools → Serial Monitor** and select **9600 baud**.
3. Scan your RFID card/tag and note the UID shown.
4. Replace the example line in the sketch:

```cpp
const byte AUTHORIZED_UID[] = {0xDE, 0xAD, 0xBE, 0xEF};
```

5. Enter your own UID bytes and upload the sketch again.

## Servo Adjustment
The example uses locked angle `0` and unlocked angle `90`. Adjust `SERVO_LOCKED_ANGLE` and `SERVO_UNLOCKED_ANGLE` to suit your mechanical lock.

## Repository Structure
```text
RFID-Smart-Door-Lock/
├── README.md
├── RFID_Smart_Door_Lock.ino
├── images/
│   ├── project-overview.jpg
│   └── circuit-diagram.jpg
└── LICENSE
```

Add your own project photos and the updated circuit diagram to the `images` folder.

## Safety Notes
- **RC522 power:** Use 3.3V. Do not connect its VCC to 5V.
- **Servo power:** A servo may draw more current than the Arduino can safely supply. Use a suitable regulated supply if needed and share ground.
- **Prototype limitation:** This is an educational prototype, not a certified security lock. Do not rely on it as the only security mechanism for a real door.
- For a real installation, ensure a suitable mechanical emergency-egress arrangement remains usable if electronics or power fail.

## Future Improvements
- OLED display for access status.
- Multiple authorised RFID cards/tags.
- Access event logging.
- Improved enclosure and mechanical lock design.

## Author
**Kartikeya VV**

Arduino and embedded-systems learning project.
