# Projektübersicht

Dieses Projekt implementiert ein System zur seriellen Kommunikation und Bluetooth Low Energy (BLE) auf einem Arduino-kompatiblen Mikrocontroller. Es umfasst die Verwaltung von LED-Anzeigen, die Verarbeitung von seriellen Nachrichten und die Integration von BLE-Funktionalität zur Kommunikation mit externen Geräten.

## Inhaltsverzeichnis

* [Setup und Installation](#setup-und-installation)
* [Fehlerbehandlung](#fehlerbehandlung)
* [Hardware-Dokumentation](#hardware-dokumentation)

## Setup und Installation

1. Klone das Repository:
    ```sh
    git clone <repository-url>
    cd <repository-directory>
    ```

2. Lade die benötigten Bibliotheken in der Arduino IDE herunter:
    * BLEDevice
    * Arduino.h
    * HardwareSerial.h

3. Öffne das Projekt in der Arduino IDE.

4. Verbinde den Mikrocontroller mit dem Computer und lade den Sketch hoch.

## Fehlerbehandlung

Das System enthält Mechanismen zur Fehlerbehandlung und Pin-Validierung. Wenn ein Fehler auftritt, wird eine entsprechende Fehlermeldung ausgegeben und die rote LED blinkt. Dies wird durch die Funktion `handleError` realisiert. Ungültige Pins werden durch die Funktion `isValidPin` überprüft, bevor Aktionen wie das Setzen des LED-Zustands oder das Blinken ausgeführt werden.

Beispiel:
```cpp
void handleError(const String &errorMessage) {
    DEBUG_PRINT("Error: " + errorMessage);
    blinkLed(redLedPin, 1000);
}

bool isValidPin(int pin) {
    for (int i = 0; i < NUM_LED_PINS; i++) {
        if (ledPins[i] == pin) {
            return true;
        }
    }
    return false;
}
```

## Hardware-Dokumentation

### Schaltplan der Platine

Der Schaltplan der Platine ist unten dargestellt. Die Datei ist in mehreren Formaten verfügbar:

- [PDF Version](./schematics/circuit-diagram.pdf)
- [PNG Version](./schematics/circuit-diagram.png)
- [SVG Version](./schematics/circuit-diagram.svg)

### Schaltplan anzeigen

![Schaltplan der Platine](./schematics/circuit-diagram.png)

### PCB-Design

Das PCB-Design der Platine ist ebenfalls verfügbar. Die Datei ist in mehreren Formaten verfügbar:

- [Gerber Files (ZIP)](./pcb/pcb-design.zip)
- [PDF Version](./pcb/pcb-design.pdf)
- [PNG Version](./pcb/pcb-design.png)
- [SVG Version](./pcb/pcb-design.svg)

### PCB-Design anzeigen

![PCB-Design](./pcb/pcb-design.png)
