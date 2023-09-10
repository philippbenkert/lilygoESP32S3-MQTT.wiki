# ESP32 Water Management System: GitHub Wiki

## Inhaltsverzeichnis

1. [Einführung](#einführung)
2. [Systemübersicht](#systemübersicht)
3. [Installation und Setup](#installation-und-setup)
   - [Abhängigkeiten](#abhängigkeiten)
   - [WiFi und MQTT Konfiguration](#wifi-und-mqtt-konfiguration)
   - [GPS Modul Setup](#gps-modul-setup)
4. [Funktionsweise](#funktionsweise)
   - [WiFi Verbindung](#wifi-verbindung)
   - [MQTT Kommunikation](#mqtt-kommunikation)
   - [GPS Tracking](#gps-tracking)
   - [Relaissteuerung](#relaissteuerung)
   - [Temperatur- und Drucksensorik](#temperatur-und-drucksensorik)
5. [Web-Interface](#web-interface)
6. [MQTT Topics und Nachrichten](#mqtt-topics-und-nachrichten)
7. [Fehlerbehebung](#fehlerbehebung)
8. [Beitragen](#beitragen)
9. [Lizenz](#lizenz)
10. [Danksagungen](#danksagungen)

---

### Einführung

Willkommen im Wiki des ESP32 Water Management Systems. In der heutigen Zeit, in der die Ressourcenknappheit und das Umweltbewusstsein immer mehr in den Vordergrund rücken, ist es von entscheidender Bedeutung, Technologien zu entwickeln, die eine effiziente und nachhaltige Nutzung von Ressourcen ermöglichen. Das ESP32 Water Management System ist ein solches Projekt, das darauf abzielt, die Verwaltung und Überwachung von Wassersystemen zu optimieren.

Das System kombiniert modernste Technologie mit praktischen Anwendungen, um eine umfassende Lösung für die Herausforderungen im Bereich Wassermanagement zu bieten. Es nutzt den leistungsstarken ESP32 Mikrocontroller, um eine Vielzahl von Funktionen auszuführen, von der Datenerfassung über die Gerätesteuerung bis hin zur Kommunikation mit anderen Systemen über das MQTT-Protokoll.

Ein weiteres herausragendes Merkmal dieses Systems ist die Integration eines GPS-Tracking-Moduls. Dies ermöglicht es dem System, genaue Standortdaten zu sammeln, was besonders nützlich ist, wenn es in mobilen Anwendungen oder in großflächigen Wassermanagementprojekten eingesetzt wird.

Das ESP32 Water Management System ist nicht nur ein technisches Projekt, sondern auch ein Zeugnis für die Möglichkeiten, die sich eröffnen, wenn Technologie und Innovation auf reale Probleme angewendet werden. Es zeigt, wie durch den Einsatz von Technologie Wasserressourcen effizienter genutzt, verschwendetes Wasser reduziert und letztlich ein Beitrag zum Umweltschutz geleistet werden kann.

In diesem Wiki werden Sie eine detaillierte Übersicht über das System, seine Funktionen, die Installation und Konfiguration sowie viele andere nützliche Informationen finden. Es dient als umfassender Leitfaden für alle, die das System nutzen, modifizieren oder einfach mehr darüber erfahren möchten.

---



### Systemübersicht

1. **Kommunikation:**
    - **WiFi:** Verbindung zum lokalen Netzwerk.
    - **MQTT (PubSubClient):** Für die Kommunikation mit anderen Geräten oder Servern.
    - **OTA (Over-The-Air):** Ermöglicht das Hochladen von Firmware über das Netzwerk.
    - **WebServer:** Lokaler Server für die Einstellungsseite.

2. **Sensoren:**
    - **GPS (Adafruit_GPS):** Erfasst GPS-Daten.
    - **Drucksensor:** Erfasst den Wasserdruck.
    - **Temperatursensor (DS18B20):** Erfasst die Temperatur.

3. **Aktuatoren:**
    - **Shift Register (ShiftRegister74HC595):** Steuert mehrere Relais.
    - **Solid State Relais (SSR):** Steuert die Heizung.
    - **Relais:** Steuert verschiedene Geräte wie Wasserversorgung, Boilerheizung, UVC-Licht, Kühlschränke und Inverter.

4. **Speicher:**
    - **Preferences:** Speichert Einstellungen wie SSID, Passwort und MinDruck.

5. **Logik:**
    - **Kalman-Filter:** Glättet GPS-Daten.
    - **Wasser- und Heizungsmanagement:** Steuert die Wasserversorgung und die Heizung basierend auf dem Wasserdruck.
    - **Alarm:** Sendet einen Alarm, wenn der Wasserdruck zu niedrig ist.

6. **Konstanten und Variablen:** 
    - Speichern von Einstellungen, Zuständen und anderen Daten.

7. **Funktionen:**
    - **setup() und loop():** Hauptfunktionen des Arduino-Codes.
    - **callback():** Wird aufgerufen, wenn eine MQTT-Nachricht empfangen wird.
    - **sendData():** Sendet GPS-Daten über MQTT.
    - **berechneUndSendeDruck():** Berechnet den Wasserdruck und sendet ihn über MQTT.
    - **manageWaterAndHeating():** Steuert die Wasserversorgung und die Heizung.
    - **handleGPSData():** Verarbeitet GPS-Daten.
    - **setup_wifi():** Verbindet das Gerät mit dem WiFi-Netzwerk.
    - **handleRoot():** Webserver-Handler für die Hauptseite.


---

## Installation und Setup

### Voraussetzungen:
- ESP32 Mikrocontroller
- Verschiedene Sensoren und Module (wie im Code angegeben)
- Arduino IDE oder eine ähnliche Entwicklungsumgebung

### Schritte:

1. **Bibliotheken installieren**:
   - Öffnen Sie die Arduino IDE und navigieren Sie zu `Sketch > Bibliothek einbinden > Bibliotheken verwalten`.
   - Suchen und installieren Sie die folgenden Bibliotheken:
     - WiFi
     - PubSubClient
     - ShiftRegister74HC595
     - Adafruit_GPS
     - SoftwareSerial
     - ESPmDNS
     - WiFiUdp
     - ArduinoOTA
     - WebServer
     - Preferences
     - OneWire
     - DallasTemperature
     - U8g2lib

2. **Hardware-Setup**:
   - Verbinden Sie die Sensoren und Module gemäß den im Code angegebenen Pins. Zum Beispiel:
     - SENSOR_PIN sollte mit Pin 14 des ESP32 verbunden werden.
     - SER_Pin, RCLK_Pin und SRCLK_Pin sollten mit den Pins 7, 5 und 6 verbunden werden.
     - DS18B20_PIN sollte mit Pin 9 verbunden werden.
     - ... (Fahren Sie mit den anderen Pins im Code fort)

3. **Netzwerkeinstellungen**:
   - Aktualisieren Sie die `ssid` und `password` Variablen im Code mit den Daten Ihres WLAN-Netzwerks.
   - Stellen Sie sicher, dass der MQTT-Server unter der im Code angegebenen IP-Adresse (`mqtt_server`) erreichbar ist.

4. **Code auf den ESP32 hochladen**:
   - Verbinden Sie den ESP32 über ein USB-Kabel mit Ihrem Computer.
   - Wählen Sie in der Arduino IDE das richtige Board und den Port aus.
   - Klicken Sie auf den Upload-Button, um den Code auf den ESP32 zu übertragen.

5. **Webserver-Zugriff**:
   - Nachdem der Code erfolgreich auf den ESP32 hochgeladen wurde, sollte der Webserver starten.
   - Sie können auf den Webserver zugreifen, indem Sie `http://esp32.local` in einem Webbrowser eingeben (ersetzen Sie `esp32` durch den tatsächlichen Hostnamen, wenn Sie ihn geändert haben).
   - Hier können Sie verschiedene Einstellungen vornehmen und den Status Ihrer Geräte überprüfen.

6. **MQTT-Kommunikation**:
   - Der ESP32 wird versuchen, sich mit dem MQTT-Server zu verbinden und Daten zu senden/empfangen.
   - Sie können die MQTT-Nachrichten überwachen und steuern, indem Sie ein MQTT-Client-Tool verwenden.

7. **Weitere Einstellungen**:
   - Sie können zusätzliche Einstellungen und Anpassungen direkt im Code vornehmen, z. B. die Aktualisierungsrate des GPS ändern, die Baudrate anpassen usw.

8. **Testen**:
   - Überprüfen Sie, ob alle Sensoren und Module korrekt funktionieren und die Daten korrekt an den MQTT-Server gesendet werden.
   - Testen Sie auch die Webserver-Funktionalität und stellen Sie sicher, dass Sie Einstellungen ändern und den aktuellen Status anzeigen können.

### Hinweise:
- Achten Sie beim Anschließen der Sensoren und Module an den ESP32 auf die richtige Polarität und Spannung.
- Stellen Sie sicher, dass Ihr MQTT-Server korrekt konfiguriert ist und auf Anfragen von externen Geräten reagiert.
- Bei Problemen überprüfen Sie die serielle Konsole in der Arduino IDE auf Fehlermeldungen oder Debug-Ausgaben.

Viel Erfolg bei der Einrichtung und Nutzung Ihres ESP32-Systems!
#### Abhängigkeiten

Bevor Sie mit der Installation beginnen, stellen Sie sicher, dass Sie alle benötigten Bibliotheken installiert haben. Eine Liste der Abhängigkeiten finden Sie im Abschnitt "Dependencies" der README.

#### WiFi und MQTT Konfiguration

Aktualisieren Sie die `ssid` und `password` Variablen mit Ihren WiFi-Anmeldedaten. Stellen Sie außerdem sicher, dass der `mqtt_server` auf die IP-Adresse Ihres MQTT-Brokers zeigt.

#### GPS Modul Setup

Das GPS-Modul sollte so positioniert werden, dass es eine klare Sicht auf den Himmel hat. Dies gewährleistet eine genaue Positionsbestimmung.

---

### Funktionsweise

#### WiFi Verbindung

Bei der Initialisierung versucht das System, eine Verbindung zum angegebenen WiFi-Netzwerk herzustellen.

#### MQTT Kommunikation

Nach dem Verbindungsaufbau mit dem WiFi-Netzwerk stellt das System eine Verbindung zum MQTT-Broker her und abonniert verschiedene Topics.

#### GPS Tracking

Das System liest GPS-Daten und filtert sie mit einem Kalman-Filter.

#### Relaissteuerung

Das System kann bis zu 6 Relais steuern, um verschiedene Geräte ein- oder auszuschalten.

#### Temperatur- und Drucksensorik

Das System liest Daten von einem DS18B20 Temperatursensor und einem Drucksensor.

---

### Web-Interface

Das System verfügt über ein Web-Interface, über das Benutzer verschiedene Einstellungen anzeigen und ändern können.

---

### MQTT Topics und Nachrichten

Eine detaillierte Liste der MQTT-Topics und der erwarteten Nachrichtenformate finden Sie im Abschnitt "MQTT Topics" der README.

---

### Fehlerbehebung

Sollten Probleme auftreten, finden Sie im Abschnitt "Fehlerbehebung" der README eine Liste von häufigen Problemen und deren Lösungen.

---

### Beitragen

Wenn Sie zum Projekt beitragen möchten, folgen Sie den Anweisungen im Abschnitt "Beitragen" der README.

---

### Lizenz

Das Projekt steht unter der MIT-Lizenz. Weitere Details finden Sie im Abschnitt "Lizenz" der README.

---

### Danksagungen

Ein besonderer Dank geht an die Open-Source-Community, die mit ihren Bibliotheken und Tools die Realisierung dieses Projekts ermöglicht hat.