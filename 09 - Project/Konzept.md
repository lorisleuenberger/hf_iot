# Konzept – Nachttischlampe mit Uhr, Wecker und CO₂-Anzeige

Loris Leuenberger · 25B · 04.12.2026 · Auftraggeber Thomas Staub

[Initialisierungsbericht](Initialisierungsbericht.md)

## Anforderungen

| Nr. | Muss-Anforderung |
|---|---|
| A1 | Die Lampe lässt sich in Home Assistant ein- und ausschalten, dimmen und auf RGB-Farbe oder separates Weiss einstellen. |
| A2 | Das OLED zeigt Ortszeit (HH:MM, Europe/Zurich) und CO₂ in ppm. Der ESP liest den Sensor alle 30 s. Fehlt ein Wert oder bleibt eine neue Messung 90 s aus, steht im CO₂-Feld „–“. |
| A3 | Eine tägliche Weckzeit und die Freigabe werden in Home Assistant eingestellt und auf dem ESP gespeichert. Ab 15 min vorher steigt die Helligkeit, ab 60 s vorher die Lautstärke. Beide erreichen zur Weckzeit ihr eingestelltes Maximum. |
| A4 | Sobald der Ton startet, zeigt das OLED vier zufällig gewählte Pfeile. Ein Fehler setzt die Eingabe auf den ersten Pfeil zurück. Die korrekte Folge oder der Stopp in Home Assistant schaltet Licht und Ton aus. Schlummern ist nicht vorgesehen. |
| A5 | Nach der Zeitsynchronisation funktionieren Alarm und D-Pad bei WLAN- oder Home-Assistant-Ausfall weiter. Nach einem Neustart mit ungültiger Uhrzeit zeigt das OLED „Zeit fehlt“ und der Wecker wartet auf die Synchronisation. |

Optional sind ein 3D-Druck-Gehäuse und zusätzliche Zimmerlampen. Für die Abgabe genügt ein kompakter Aufbau mit befestigten Modulen und berührungsgeschützten Anschlüssen.

## Variantenentscheid

| Variante | Technisch | Organisatorisch | Wirtschaftlich |
|---|---|---|---|
| **A · ESPHome, Wecker lokal** | Erfüllt den Funktionsumfang im Entwurf. Alarm und Minigame laufen auf dem ESP32-S3. | Ein Gerät und die bestehende Home-Assistant-Installation. | CHF 100–150 Material, davon CHF 35–50 für CO₂. |
| B · Weckerlogik in Home Assistant | Licht, Ton und Spiel benötigen zur Weckzeit eine Verbindung zur Zentrale. | Einrichtung in ESPHome und Home Assistant, laufender Betrieb der Zentrale für jeden Alarm. | Gleiches Materialbudget, zusätzlicher Aufwand für die verteilte Fehlersuche. |
| C · Philips SmartSleep HF3519/01 plus CO₂-Anzeige | Das Kaufgerät bietet Licht- und Tonrampe. CO₂, Pfeilspiel und Home-Assistant-Steuerung wären separat zu lösen. | Weniger Montage, mehrere Geräte und Bedienoberflächen. | CHF 195.90 UVP für den Lichtwecker, dazu ein separates CO₂-Gerät. [Philips](https://www.philips.ch/c-p/HF3519_01) |

**Entscheid für A.** Der Wecker bleibt nach der Zeitsynchronisation lokal bedienbar. ESPHome liefert die Treiber. Die bestehende Home-Assistant-Installation läuft als VM auf einem MacBook. Loris baut und testet das Gerät. Thomas nimmt die vorgeführten Funktionen ab. [Home-Assistant-Installation im Portfolio](../05%20-%20HomeAssistant/05B%20-%20HomeAssistant%20Installation.md)

## System und Fertigprodukte

```mermaid
flowchart LR
    HA["Home Assistant<br/>Licht, Weckzeit, Freigabe, Stopp, CO₂"]
    NTP["SNTP-Zeitquelle"]
    ESP["ESP32-S3 · ESPHome<br/>Wecker und Pfeilspiel"]
    HA <-->|"WLAN · verschlüsselte API"| ESP
    NTP -->|"WLAN · Uhrzeit"| ESP
    ESP <-->|"I²C"| SCD["SCD41 · CO₂"]
    ESP -->|"I²C"| OLED["OLED · Uhr, CO₂, Pfeile"]
    PAD["D-Pad"] -->|"GPIO"| ESP
    ESP -->|"RMT · 3,3 V"| PE["SN74AHCT125"]
    PE -->|"Daten · 5 V"| LED["SK6812 RGBW"]
    ESP -->|"I²S"| AMP["MAX98357A"]
    AMP --> LS["4 Ω / 3 W Lautsprecher"]
```

| Fertigprodukt | Auswahl und Integration | Budget |
|---|---|---:|
| ESP32-S3 DevKitC-1 N8R8, OLED, D-Pad | DevKit mit WLAN und passenden Schnittstellen. OLED-Modul 1,3″ mit 128 × 64 Pixeln, SH1106 als Planungsannahme. SSD1306 ist bei abweichendem Modul ebenfalls unterstützt. Vier Richtungstasten über GPIO. [Espressif](https://docs.espressif.com/projects/esp-idf/en/v4.4.3/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html) · [OLED-Treiber](https://esphome.io/components/display/ssd1306/) | CHF 25–35 |
| Sensirion SCD41 | Optisches CO₂-Modul, I²C-Adresse 0x62. Der SCD41 ist für 400–5000 ppm spezifiziert. Der SCD40 ist eine Ausweichoption mit kleinerem spezifiziertem Bereich. [SCD41](https://sensirion.com/products/catalog/SCD41) · [SCD40](https://sensirion.com/products/catalog/SCD40) | CHF 35–50 |
| SK6812 RGBW, SN74AHCT125 | 5-V-Streifen mit eigenem Weisskanal als Vorteil gegenüber einem reinen RGB-Streifen. Auslegung auf ungefähr 1 m und 30 LEDs. RMT steuert den Streifen über den 5-V-Pegelwandler. [RGBW-Referenzstreifen](https://www.adafruit.com/product/2832?length=1) · [RMT-Treiber](https://esphome.io/components/light/esp32_rmt_led_strip/) · [TI](https://www.ti.com/product/SN74AHCT125) | CHF 15–25 |
| MAX98357A, 4-Ω-Lautsprecher | I²S-Modul und Lautsprecher ermöglichen einen lokal erzeugten Weckton mit veränderbarer Lautstärke. Die Maximalleistung wird auf den 3-W-Lautsprecher abgestimmt. [Analog Devices](https://www.analog.com/en/products/MAX98357A.html) · [ESPHome RTTTL](https://esphome.io/components/rtttl/) | CHF 8–15 |
| Netzteil und Anschlussmaterial | Geregeltes 5-V-/5-A-Steckernetzteil, Sicherung, Verteiler, Kabel, Steckverbinder, Widerstand und Kondensator. | CHF 17–25 |
| **Total** | **Planwerte inkl. Versandreserve im Anschlussmaterial. Gehäuse separat.** | **CHF 100–150** |

**Verdrahtungsplan.** Das 5-V-Netzteil speist über Sicherung und Verteiler den Streifen, den Pegelwandler, den Verstärker und den 5-V-Eingang des DevKits. Alle Module teilen GND. OLED und SCD41 hängen am 3,3-V-I²C-Bus. Beim Flashen über USB wird die externe 5-V-Zufuhr am DevKit getrennt. [Espressif](https://docs.espressif.com/projects/esp-idf/en/v4.4.3/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html)

| Signal | Geplante Pins und Anschlüsse |
|---|---|
| I²C | GPIO8 SDA / GPIO9 SCL, OLED 0x3C als Annahme, SCD41 0x62 |
| LED | GPIO10 → SN74AHCT125 → 330 Ω → DIN. 1000 µF (mind. 10 V) zwischen 5 V und GND beim LED-Eingang. |
| Audio | GPIO11 BCLK / GPIO12 LRCLK / GPIO13 DIN. Lautsprecher an beide Lautsprecherausgänge des MAX98357A. |
| D-Pad | GPIO4/5/6/7 für oben/rechts/unten/links, ein optionaler Mittelkontakt an GPIO14. Pull-ups, Schaltkontakte gegen GND, 25 ms Entprellung. |

## Weckablauf und kritische Teilsysteme

```mermaid
flowchart LR
    W["Bereit · gültige Zeit"]
    L["T − 15 min · Licht steigt"]
    A["T − 60 s · Ton steigt, Pfeile erscheinen"]
    S["Alarm beendet · Uhr und CO₂ sichtbar"]
    W -->|"Wecker aktiv"| L
    L --> A
    A -->|"Falsche Taste · Eingabe zurücksetzen"| A
    A -->|"Vier richtige Pfeile"| S
    L -->|"Stopp in Home Assistant"| S
    A -->|"Stopp in Home Assistant"| S
    S -->|"Nächstes Weckdatum"| W
```

Der ESP führt die per SNTP synchronisierte Uhrzeit bei einem Verbindungsabbruch weiter. Beim Wecken hat die Weckerlogik Vorrang vor der Lichtsteuerung. Der ESP speichert das bestätigte Weckdatum dauerhaft und sperrt so den gleichen Termin. Bei der Zeitumstellung gilt für die übersprungene Stunde 03:00, für die doppelte Stunde der erste passende Zeitpunkt. Nach einem verpassten Wecktermin wird am nächsten Tag wieder geweckt. [ESPHome SNTP](https://esphome.io/components/time/sntp/) · [ESPHome API](https://esphome.io/components/api/)

| Kritisches Teilsystem | Bewertung und Massnahme |
|---|---|
| Strom und LED-Daten | Hoch. Spannungsabfall kann ESP-Neustarts und LED-Flackern verursachen. Separate Zuleitungen am Verteiler, gemeinsame Masse, Pegelwandler, Pufferkondensator und Sicherung passend zur Belastbarkeit der Leitungen und Stecker. |
| Uhrzeit, WLAN und Stromausfall | Hoch. Weckzeit und Freigabe auf dem ESP speichern. WLAN- und API-Neustart bei Verbindungsverlust abschalten. Nach einem Stromausfall ist eine erneute Zeitsynchronisation nötig. |
| Ton und LED gleichzeitig | Mittel. Lautstärke begrenzen. Unter gleichzeitiger Last auf Störgeräusche, Flackern und Neustarts prüfen. |
| CO₂, OLED und D-Pad | Mittel. Sensor belüftet und mit Abstand zu LED und Verstärker montieren. I²C-Adressen am Aufbau prüfen. Tasten entprellen, die Pfeile gross und kontrastreich zeigen. |

## Machbarkeitsnachweis

| Nachweis vom 04.12.2026 | Ergebnis |
|---|---|
| Strombilanz bei 5 V | 30 × 0,08 A + 1,5 A Reserve für Board, Sensor, OLED und Ton = **3,9 A**. Das 5-A-Netzteil hat rechnerisch 1,1 A Reserve. Bei 60 LEDs wären es 6,3 A. LED-Anzahl und Stromaufnahme am realen Streifen prüfen. [Adafruit, 30 LEDs/m](https://www.adafruit.com/product/2832?length=1) |
| ESPHome 2026.8.1, Test-Firmware für ESP32-S3 | `esphome compile lampe.yaml` meldete `Successfully compiled program.` Der Build enthält RGBW/RMT, OLED und SCD41 auf I²C, I²S-Ton, D-Pad, die Weckerlogik und die verschlüsselte API. Belegt sind 22,9 % der App-Partition und 32,9 % des verfügbaren statischen RAM. |
| C++-Prototyp der Weckerlogik, lokal ausgeführt | **8 von 8 Tests bestanden.** Ungültige Zeit, deaktiviert/ausserhalb Startfenster, Lichtrampe mit Zieldatum am Folgetag, Tonrampe, falsche Eingabe, korrekte Folge, Sperre nach Stopp und direkter Stopp am Folgetag. Die Tests nutzten vorgegebene Zeiten und eine feste Pfeilfolge. |

Die Stromauslegung ist berechnet, die Test-Firmware kompiliert und die Weckerlogik im Modell geprüft. Der Gesamtnachweis am aufgebauten Gerät folgt mit den folgenden Tests.

## Testkonzept

Loris protokolliert Soll, Ist und Ergebnis. Als Belege dienen Strommessung, ESPHome-Log und ein kurzes Video der Wecksequenz.

| Test | Durchführung und Soll-Ergebnis |
|---|---|
| T1 · Licht und Last (A1) | Farben, Weiss und Dimmen in Home Assistant prüfen. Bei zehn Minuten LED- und Audiolast bleibt der Strom bei höchstens 4,0 A und die Spannung am LED-Ende bei mindestens 4,75 V. Licht und Firmware laufen stabil. |
| T2 · Anzeige (A2) | Uhr mit Home Assistant vergleichen, CO₂ in Raumluft und nach Lüftung beobachten. OLED und Home Assistant zeigen denselben Messwert. Bei ausbleibenden Messungen zeigt das OLED nach 90 s „–“. |
| T3 · Wecken und Spiel (A3–A4) | Testzeit setzen und beide Rampen messen. Licht startet 15 min, Ton 60 s vor der Weckzeit. Eine falsche Taste setzt den Fortschritt zurück. Richtige Pfeilfolge und HA-Stopp in getrennten Durchläufen prüfen. Licht und Ton enden jeweils. |
| T4 · Ausfälle (A5) | Nach Synchronisation zuerst Home Assistant, dann WLAN trennen. Der Alarm startet trotzdem und lässt sich am D-Pad beenden. Nach Neustart ohne Zeitquelle bleibt er bis zur Synchronisation gesperrt. |
| T5 · Zeitgrenzen (A3, A5) | Weckzeit kurz nach Mitternacht setzen. Die Lichtrampe beginnt am Vortag. Zeitumstellungen mit vorgegebenen Uhrzeiten simulieren. Nach Bestätigung bleibt derselbe Termin auch nach Neustart gesperrt. |

## Einführung und Migration

1. Gerät aufbauen, per USB flashen und über die verschlüsselte API zur vorhandenen Home-Assistant-Instanz hinzufügen. WLAN- und API-Zugangsdaten in `secrets.yaml` ablegen. [ESPHome Sicherheit](https://esphome.io/guides/security_best_practices/)
2. Konfiguration und Home-Assistant-Einstellungen sichern. Weckzeit im Dashboard eintragen und den bisherigen Wecker im Probebetrieb parallel verwenden.
3. Nach bestandenen Tests und einem erfolgreichen Probelauf über Nacht auf die Nachttischlampe umstellen. Bei Problemen den bisherigen Wecker weiterverwenden und bei Bedarf die gesicherte Konfiguration einspielen. Zu übernehmen ist nur die bisherige Weckzeit.

## Zeitplan

| Termin 2026 | Ergebnis |
|---|---|
| **13.11.** | Initialisierungsbericht abgeschlossen |
| KW 48–49 | Hardwarelieferung gemäss Initialisierungsbericht, Lieferstand und Bauteile prüfen. Aufbau vorbereiten. |
| **04.12.** | Konzept mit Variantenentscheid und erstem Machbarkeitsnachweis |
| 07.–13.12. · KW 50 | Hardware aufbauen, ESPHome konfigurieren, Module einzeln prüfen und Home Assistant anbinden |
| 14.–17.12. · KW 51 | Gesamttests, Probelauf über Nacht, Fehler beheben und Demo vorbereiten |
| **18.12.** | Abschluss Realisierung und Präsentation mit verkürzter Wecksequenz, Pfeilspiel, HA-Stopp und CO₂-Anzeige |

Geplanter Gesamtaufwand gemäss Initialisierungsbericht: **15–25 Stunden** für Planung, Beschaffung, Aufbau, Programmierung und Tests.
