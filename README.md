# Absaugung-Lasercutter
Projekttagebuch und Dokumentation zum Bau einer Absauge für den blauen Laser Cutter des Makerspace Wiesbaden

# Controller-Software (Programmbeschreibung)

Die Steuerungssoftware läuft auf einem **WEMOS D1 mini** (ESP8266) und ist mit **PlatformIO** gebaut (Datei `src/main.cpp`). Der Code kann über **OTA-Programming** geladen werden: `http://<IP-Adresse>/update`.

## Funktionsumfang
- **Laser-Signal-Überwachung:** Der STATUS-Ausgang des Laser-Cutter-Controllers wird ständig abgetastet. Läuft ein Laser-Job an, schaltet der Controller die Absaugung ein; nach Jobende läuft sie für eine einstellbare Nachlaufzeit (Standard 60 s, einstellbar per MQTT) mit reduzierter Drehzahl weiter.
- **Lüftersteuerung:** Der Radiallüfter wird **ein- und ausgeschaltet** (keine variable Drehzahlregelung – die frühere PWM-Steuerung wurde entfernt; der Lüfterausgang liegt auf D0/GPIO16, das keine PWM unterstützt). Nach Jobende läuft die Absaugung für die einstellbare Nachlaufzeit (Standard 60 s, per MQTT) mit voller Leistung weiter.
- **Druckdifferenzmessung:** Zwei MPX2010DP-Drucksensoren (via HX711-ADC-Modulen) messen die Druckdifferenz vor und nach den Filterstufen (Aktivkohlefilter / Filter). Daraus erkennt das übergeordnete System, wann Filter oder Aktivkohle gewechselt werden müssen.
- **Automatischer Tara-Abgleich:** Alle 5 Minuten prüft der Controller die Nullpunktwerte der Sensoren (nur bei ausgeschalteter Absaugung) und speichert sie im EEPROM. Ein manuelles Tara ist per MQTT-Befehl möglich.
- **Heartbeat & Monitoring:** Sendezeit und IP-Adresse sowie alle Messwerte werden periodisch per MQTT publiziert.

## MQTT-Topics
| Richtung | Topic | Inhalt |
|---|---|---|
| Publish | `lcfilter/heartbeat` | Sendezeit (Heartbeat) |
| Publish | `lcfilter/time` | Zeit |
| Publish | `lcfilter/statusmsg` | Statusmeldungen (z. B. Power-On-Reset) |
| Publish | `lcfilter/value_1` / `lcfilter/value_2` | Messwerte Kanal 1 / 2 |
| Publish | `lcfilter/PressureDifference` | Druckdifferenz beider Kanäle (JSON) |
| Publish | `lcfilter/blower_active` | Lüfterstatus (0/1) |
| Publish | `lcfilter/nachlauf` | aktuelle Nachlaufzeit (s) |
| Publish | `lcfilter/ip` | aktuelle IP-Adresse |
| Publish | `lcfilter/laser` | Laserstatus (0/1) |
| Subscribe | `lcfilter/cmnd/data` | Befehle: `tara`, `nachlauf<N>` (N = Wert in Sekunden) |

## Aufgaben / Tasks (TaskScheduler)
| Task | Intervall | Funktion |
|---|---|---|
| t1 | 5 s | `mainloop()` – Hauptaufgabe, Messwerte verarbeiten und publizieren |
| t2 | 200 ms | `convert()` – Sensorwerte abholen / nächste Umwandlung starten |
| t3 | 10 s | `heartbeat()` – Zeit und IP-Adresse senden |
| t4 | 250 ms / 1 s | `check_laser()` – Laser-STATUS prüfen und Lüfter schalten |
| t5 | einmalig | `blower_off()` – Lüfter abschalten nach Nachlaufzeit |
| t6 | einmalig | `publish_data()` – Lüfterstatus senden |
| t7 | 5 min | `check_tara()` – periodischer Tara-Abgleich |

## Ausfallsicherheit (seit Version 1.0.6)
Die Lüftersteuerung hängt **nicht** von WLAN oder MQTT ab:
- Beim Start wird nur begrenzte Zeit auf WLAN (max. 20 s) bzw. NTP-Zeit (max. 10 s) gewartet, danach läuft der Controller **offline weiter**.
- Ohne Verbindung schaltet die Absaugung weiterhin automatisch mit dem Laser ein/aus.
- WLAN-Reconnect geschieht im Hintergrund (Auto-Reconnect), MQTT wird alle 5 s nicht-blockierend neu verbunden.

## Pinbelegung
| Funktion | MCU-Pin |
|---|---|
| HX711 #1 – dout / sck | D2 / D1 |
| HX711 #2 – dout / sck | D6 / D5 |
| Lüfter (Blower) | D0 |
| Laser-STATUS-Signal | D7 |

Die Zugangsdaten (WLAN, MQTT-Broker) liegen in `src/Credentials_ms.h` und sind nicht Teil des Repositories.

# Neuanfang im September 2023
## April 2024
Nun kann man schon was erkennen - das Prokekt nimmt 'Formen an'.<br><br>
![IMG_4083](https://github.com/makerspace-wi/Absaugung-Lasercutter/assets/42463588/7caaabd1-d47c-443e-bb37-2cc0cce74798)
<br><br>
Im folgenden der Controller. Dieser soll über das MQTT-Protokoll die Druckdifferenz von 2 Filterstufen publizieren, damit unser System erkennen kann, wann Filter oder Aktivkohle gewechselt werden müssen. Der Controller kontrolliert ständig das STATUS-Signal des Laser Cutter Controllers und schaltet die Absauge ein, sobald ein Laser Job anläuft, bzw. wenn der Job beendet ist mit 60-Sekunden Nachlauf wieder ab. Der Controller gibt/regelt auch die Drehzahl des Radiallüfters im Bereich von 0 - 100%.<br><br>
![IMG_4047](https://github.com/makerspace-wi/Absaugung-Lasercutter/assets/42463588/85fd7a4b-b50c-48e3-a376-77f0b59643b4)
<br><br>
Unsere Lösung für den Aktivkohlefilter:
<br><br>
![20240227_000257](https://github.com/makerspace-wi/Absaugung-Lasercutter/assets/42463588/6fd59ab0-0fc3-42bd-ba91-f598edced4b1)
## März 2024
Was lange währt - wird endlich gut!

Es hat 3 Anläufe gebraucht, bis sich endlich in 2023 ein zuverlässiges, motiviertes, passioniertes Team gebildet hat. Das Ziel des Teams ist/war, eine Absaugvorrichtung für unseren 100W CO2 Laser Cutter zu bauen.
Diese soll wesentlich leiser sein, Partikel und Feinstaub der Rauchgase filtern und auch Gerüche minimieren (Aktivkohlefilter).
<br><br>
Die Auswahl für den Radiallüfter fiel auf folgendes Modell:
<img width="1201" alt="Bildschirmfoto 2024-03-24 um 10 43 13" src="https://github.com/makerspace-wi/Absaugung-Lasercutter/assets/42463588/28276b9f-f6ed-42b6-bb7f-64bb34a18ba6">
<br>Es handelt sich dabei um einen leise laufenden 3-Phasen Lüfter, der mittels Frequenzumrichter in der Drehzahl geregelt werden kann.
<br><br>
Im folgenden die erste Entwurfszeichnung (Copyright Orlando E.), gemäß den Vorstellungen des Technik-Teams:<br>
<img width="868" alt="Bildschirmfoto 2024-03-24 um 11 00 09" src="https://github.com/makerspace-wi/Absaugung-Lasercutter/assets/42463588/21055f00-2300-48db-9dea-afb4f44dce12">

<img src="https://user-images.githubusercontent.com/42463588/142736131-a84f6ed4-6690-4161-a7e6-33251ddabb04.jpg" width="400">


