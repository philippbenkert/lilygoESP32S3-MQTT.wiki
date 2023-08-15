Wiki-Seite: Einführung in das ESP32S3 Camper-Hausleitsystem
Überblick
Das ESP32S3 Camper-Hausleitsystem ist ein vielseitiges und integriertes System, das speziell für den Einsatz in einem Camper entwickelt wurde. Es ermöglicht die Integration in ein Hausleitsystem und verwendet MQTT zur Kommunikation, um Daten zu senden und Befehle zu empfangen.

Hauptmerkmale
WiFi-Verbindung: Automatische Verbindung zu einem vordefinierten WiFi-Netzwerk.
MQTT-Integration: Ermöglicht die Kommunikation mit anderen Geräten und Systemen über einen MQTT-Broker.
GPS-Tracking: Erfasst und verarbeitet Standortdaten in Echtzeit.
Tankfüllstandsmessung: Verwendet einen 4-20mA 0-10kPa Drucksensor, um den Füllstand des Wassertanks zu überwachen.
Steuerung von Aktoren: Mehrere Relais und ein SSR (Solid State Relay) ermöglichen die Steuerung von Geräten wie Wasserpumpen, Heizungen und Lichtern.
OTA-Updates: Unterstützt Over-the-Air-Updates für einfache Firmware-Aktualisierungen.
Sicherheitsfunktionen: Integrierte Sicherheitsüberprüfungen sorgen für einen sicheren Betrieb.
MQTT-Integration
Das System verwendet MQTT, um Daten zu senden und Befehle zu empfangen. Hier sind einige der Haupt-MQTT-Topics, die vom System verwendet werden:

/relay1 bis /relay6: Steuert die Relais.
/ssrPower: Steuert die Heizleistung des SSR.
/Wasserversorgung: Steuert die Wasserpumpe.
/Boilerheizung: Steuert die Boilerheizung.
/UVCLicht: Steuert das UVC-Licht.
pressure: Sendet den aktuellen Druckwert, der den Tankfüllstand repräsentiert.
Installation und Einrichtung
Hardware-Vorbereitung: Stellen Sie sicher, dass Sie alle notwendigen Komponenten gemäß dem bereitgestellten Schaltplan angeschlossen haben.
Software-Setup: Klonen Sie das GitHub-Projekt und installieren Sie alle erforderlichen Bibliotheken. Laden Sie den Code auf Ihren ESP32S3 hoch.
WiFi-Konfiguration: Aktualisieren Sie die SSID und das Passwort im Code, um eine Verbindung zu Ihrem WiFi-Netzwerk herzustellen.
MQTT-Konfiguration: Aktualisieren Sie die MQTT-Serveradresse und den Port im Code, um eine Verbindung zu Ihrem MQTT-Broker herzustellen.
Weiterführende Ressourcen
[MQTT-Protokoll](https://mqtt.org/)
[ESP32S3-Dokumentation](https://www.espressif.com/en/products/socs/esp32-s3)
[ArduinoOTA-Dokumentation](https://arduino-esp8266.readthedocs.io/en/latest/ota_updates/readme.html)