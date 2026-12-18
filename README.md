# RFID-Smart-Door-Lock
Arduino Uno based RFID smart door lock using RC522, servo motor and buzzer with automatic locking.
[README_RFID_Smart_Door_Lock.md](https://github.com/user-attachments/files/36529922/README_RFID_Smart_Door_Lock.md)
# RFID-Based Smart Door Lock System

An Arduino Uno--based electronic door lock that uses RFID authentication
to control a servo motor. An authorised RFID card or tag unlocks the
door, and the system automatically locks it again after a short delay.

## Project Overview

This project demonstrates a simple access-control system using an RFID
reader, Arduino Uno, and servo motor. It is designed as a
beginner-friendly embedded-systems project and can be extended with
additional security features.

## Features

-   RFID-based access control.
-   Servo motor acts as the door-lock mechanism.
-   Buzzer provides audio feedback.
-   Automatically returns to the locked position after approximately
    **10 seconds**.
-   Powered through the Arduino USB connection.
-   Simple, low-cost prototype suitable for learning Arduino and RFID
    concepts.

> **Note:** Only add an RFID card/tag to the authorised list in the
> Arduino sketch if you want it to unlock the system.

## Components Used

  Component                    Purpose
  ---------------------------- --------------------------
  Arduino Uno                  Main controller
  RFID reader module (RC522)   Reads RFID cards/tags
  RFID card/tag                User authentication
  Servo motor                  Moves the lock mechanism
  Buzzer                       Audio feedback
  Jumper wires                 Electrical connections
  USB cable                    Programming and power

## How It Works

1.  The RFID reader continuously checks for a card or tag.
2.  When a card/tag is presented, the Arduino reads its unique ID (UID).
3.  The Arduino compares the UID with the authorised UID(s) stored in
    the sketch.
4.  If the UID is authorised, the servo moves to the unlocked position
    and the buzzer provides feedback.
5.  After approximately 10 seconds, the servo returns to the locked
    position.
6.  If the UID is not authorised, access is denied and the buzzer can
    indicate the rejection.

## Wiring

The exact pin connections depend on the wiring used in your build.
Record your actual connections in this table before publishing:

  Module   Module pin   Arduino Uno pin
  -------- ------------ -----------------------------------------
  RC522    SDA / SS     `D10`\*
  RC522    SCK          `D13`\*
  RC522    MOSI         `D11`\*
  RC522    MISO         `D12`\*
  RC522    RST          `D9`\*
  RC522    3.3V         `3.3V`
  RC522    GND          `GND`
  Servo    Signal       `Update with your pin`
  Servo    VCC          `Check your servo's power requirements`
  Servo    GND          `GND`
  Buzzer   Signal (+)   `Update with your pin`
  Buzzer   GND (-)      `GND`

\*These are common RC522-to-Arduino Uno SPI connections. Confirm them
against your actual sketch and wiring before uploading. **Do not connect
the RC522 VCC to 5V; the RC522 operates at 3.3V.**

## Software Requirements

-   Arduino IDE
-   MFRC522 library
-   Servo library (included with the Arduino AVR core)

Install the **MFRC522** library through the Arduino IDE Library Manager
if it is not already installed.

## Uploading the Code

1.  Open the Arduino sketch (`.ino`) in Arduino IDE.
2.  Connect the Arduino Uno to your computer using USB.
3.  Select **Tools → Board → Arduino AVR Boards → Arduino Uno**.
4.  Select the correct port under **Tools → Port**.
5.  Upload the sketch.
6.  Open Serial Monitor if your sketch prints RFID UIDs.
7.  Add the UID of your authorised card/tag to the sketch, if required,
    and upload again.

## Repository Structure

``` text
RFID-Smart-Door-Lock/
├── RFID_Smart_Door_Lock.ino
├── README.md
├── images/
│   ├── project-overview.jpg
│   └── circuit-connection.jpg
└── LICENSE
```

Add your Arduino sketch and your own project photos to the repository.
The filenames above are suggested examples.

## Testing

-   Test with an authorised RFID card/tag.
-   Test with an unauthorised card/tag.
-   Confirm that the servo moves to the correct unlocked and locked
    positions.
-   Confirm that the system relocks after approximately 10 seconds.
-   Check the power and wiring if the RFID reader or servo behaves
    unexpectedly.

## Safety and Build Notes

-   The RC522 RFID module uses **3.3V logic and power**. Do not supply
    it with 5V.
-   Check the servo's current requirements. A servo may need a separate
    suitable power supply; if using one, connect the supply ground to
    Arduino GND.
-   This is an educational prototype, not a certified security lock. Do
    not rely on it as the only security mechanism for a real door.

## Future Improvements

-   Add an inside exit button.
-   Add an OLED screen to display access status.
-   Add a log of successful and unsuccessful access attempts.
-   Add multiple authorised cards/tags.
-   Improve enclosure and mechanical locking design.

## Author

**Kartikeya VV**

Built as an Arduino and embedded-systems learning project.

------------------------------------------------------------------------

If you use or build on this project, feel free to credit the repository.
