/*
  RFID Smart Door Lock with Inside Exit Button
  Arduino Uno + MFRC522 + Servo + Buzzer + Push Button

  Libraries: MFRC522 (Library Manager), Servo (Arduino AVR core)

  Wiring:
    RC522 SDA/SS -> D10, SCK -> D13, MOSI -> D11, MISO -> D12
    RC522 RST -> D9, VCC -> 3.3V, GND -> GND
    Servo signal -> D6
    Buzzer + -> D8, buzzer - -> GND
    Push button between D2 and GND (uses INPUT_PULLUP)

  IMPORTANT:
    - RC522 is 3.3V only; never connect its VCC to 5V.
    - Replace the example AUTHORIZED_UID with your card's UID.
    - Adjust servo angles for your mechanism.
    - Use a suitable servo supply if needed; share GND with Arduino.
*/

#include <SPI.h>
#include <MFRC522.h>
#include <Servo.h>

constexpr byte RFID_SS_PIN = 10;
constexpr byte RFID_RST_PIN = 9;
constexpr byte SERVO_PIN = 6;
constexpr byte BUZZER_PIN = 8;
constexpr byte EXIT_BUTTON_PIN = 2;

MFRC522 rfid(RFID_SS_PIN, RFID_RST_PIN);
Servo doorServo;

constexpr int SERVO_LOCKED_ANGLE = 0;
constexpr int SERVO_UNLOCKED_ANGLE = 90;
constexpr unsigned long UNLOCK_DURATION = 10000UL;
constexpr unsigned long DEBOUNCE_DELAY = 40UL;

// Replace these example bytes with your own RFID card/tag UID.
const byte AUTHORIZED_UID[] = {0xDE, 0xAD, 0xBE, 0xEF};
constexpr byte AUTHORIZED_UID_LENGTH = sizeof(AUTHORIZED_UID);

bool doorIsUnlocked = false;
unsigned long unlockStartedAt = 0;

bool lastButtonReading = HIGH;
bool stableButtonState = HIGH;
unsigned long lastDebounceTime = 0;

void beep(unsigned int frequency, unsigned int durationMs) {
  tone(BUZZER_PIN, frequency, durationMs);
  delay(durationMs);
  noTone(BUZZER_PIN);
}

void lockDoor() {
  doorServo.write(SERVO_LOCKED_ANGLE);
  doorIsUnlocked = false;
  Serial.println(F("Door locked."));
}

void unlockDoor(const __FlashStringHelper *reason) {
  doorServo.write(SERVO_UNLOCKED_ANGLE);
  doorIsUnlocked = true;
  unlockStartedAt = millis();
  Serial.print(F("Door unlocked: "));
  Serial.println(reason);
  beep(1800, 150);
}

bool isAuthorizedCard() {
  if (rfid.uid.size != AUTHORIZED_UID_LENGTH) return false;
  for (byte i = 0; i < AUTHORIZED_UID_LENGTH; i++) {
    if (rfid.uid.uidByte[i] != AUTHORIZED_UID[i]) return false;
  }
  return true;
}

void printCardUID() {
  Serial.print(F("Card UID: "));
  for (byte i = 0; i < rfid.uid.size; i++) {
    if (rfid.uid.uidByte[i] < 0x10) Serial.print('0');
    Serial.print(rfid.uid.uidByte[i], HEX);
    if (i < rfid.uid.size - 1) Serial.print(' ');
  }
  Serial.println();
}

void checkExitButton() {
  bool reading = digitalRead(EXIT_BUTTON_PIN);

  if (reading != lastButtonReading) lastDebounceTime = millis();

  if (millis() - lastDebounceTime > DEBOUNCE_DELAY) {
    if (reading != stableButtonState) {
      stableButtonState = reading;
      if (stableButtonState == LOW) {
        Serial.println(F("Inside exit button pressed."));
        unlockDoor(F("inside push button"));
      }
    }
  }
  lastButtonReading = reading;
}

void checkRFIDCard() {
  if (!rfid.PICC_IsNewCardPresent()) return;
  if (!rfid.PICC_ReadCardSerial()) return;

  printCardUID();
  if (isAuthorizedCard()) {
    Serial.println(F("Authorised card detected."));
    unlockDoor(F("authorised RFID card"));
  } else {
    Serial.println(F("Access denied."));
    beep(500, 350);
  }

  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();
}

void setup() {
  Serial.begin(9600);
  pinMode(EXIT_BUTTON_PIN, INPUT_PULLUP);
  pinMode(BUZZER_PIN, OUTPUT);

  SPI.begin();
  rfid.PCD_Init();

  doorServo.attach(SERVO_PIN);
  lockDoor();

  Serial.println(F("RFID Smart Door Lock ready."));
  Serial.println(F("Scan an authorised card or press the inside exit button."));
}

void loop() {
  checkExitButton();

  if (doorIsUnlocked && millis() - unlockStartedAt >= UNLOCK_DURATION) {
    lockDoor();
  }

  checkRFIDCard();
}
