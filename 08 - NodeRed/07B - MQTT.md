# 07B - MQTT

**Anforderung** Einen Eintrag zu MQTT im Portfolio erfassen.

## Was ist MQTT und wie funktioniert es?

MQTT ist ein schlankes Protokoll, mit dem IoT-Geräte Nachrichten austauschen. Der Name stand ursprünglich für «MQ Telemetry Transport» und wird heute einfach als Protokollname verwendet.

Die Geräte verbinden sich mit einem **Broker**. Dieser Server nimmt Nachrichten entgegen und verteilt sie. Ein **Topic** ist die Adresse einer Nachricht, zum Beispiel `wohnzimmer/temperatur`. Ein ESP32 kann dort einen Messwert veröffentlichen (**Publish**). Home Assistant und eine Anzeige können dasselbe Topic abonnieren (**Subscribe**). Der Broker leitet den Messwert dann an beide weiter.

## Die drei QoS-Stufen

**Quality of Service (QoS)** bestimmt, wie zuverlässig MQTT eine Nachricht pro Übertragungsstrecke zustellt.

| Stufe | Zustellung | Vorteil | Nachteil |
| --- | --- | --- | --- |
| QoS 0 | Höchstens einmal | Wenig Datenverkehr, da die Bestätigung entfällt | Nachrichten können verloren gehen |
| QoS 1 | Mindestens einmal | Unbestätigte Nachrichten können erneut gesendet werden | Duplikate sind möglich |
| QoS 2 | Genau einmal | Keine doppelte Zustellung | Mehr Protokollpakete und längere Übertragung |

## Birth, Death und Last Will

- **Birth-Nachricht** – Nach dem Verbinden meldet das Gerät seinen Status, zum Beispiel `online`.
- **Death-Nachricht** – Sie meldet den Status `offline`. Beim normalen Herunterfahren kann das Gerät diese Meldung selbst senden.
- **Last Will and Testament (LWT)** – Das Gerät hinterlegt beim Verbinden eine Nachricht beim Broker. Erkennt der Broker einen unerwarteten Verbindungsabbruch, veröffentlicht er diese Nachricht, zum Beispiel `offline`.

## Warum ist MQTT praktisch?

MQTT braucht wenig Bandbreite und eignet sich auch für kleine Mikrocontroller. Ein Sensor sendet seinen Messwert einmal an den Broker. Mehrere Empfänger können ihn gleichzeitig für Anzeigen oder Automatisierungen nutzen.

## Quellen

- [HiveMQ – Einführung und Herkunft des Namens](https://www.hivemq.com/blog/mqtt-essentials-part-1-introducing-mqtt/)
- [OASIS – MQTT-5.0-Spezifikation](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [ESPHome – Last Will and Birth Messages](https://esphome.io/components/mqtt/#last-will-and-birth-messages)

**KI-Deklaration** Dieser Beitrag wurde mit KI recherchiert und formuliert.
