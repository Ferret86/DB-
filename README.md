# Stellwerk Neudorf – Fahrdienstleiter-Simulation

Browserspiel: Sie sind Fahrdienstleiter (Fdl) im elektronischen Stellwerk (ESTW) des fiktiven Bahnhofs **Neudorf**
und lenken eine Frühschicht (06:00–09:00) mit rund 40 Zügen.

**Starten:** `index.html` im Browser öffnen – keine Installation, kein Server nötig.

## Einstellungen vor Dienstbeginn

| Einstellung | Auswahl |
| --- | --- |
| Bahnhof | Neudorf (5 Gleise) · Neudorf Hbf (6 Gleise + Abstellanlage mit Gleis 21/22) |
| Fahrplandichte | normal (ca. 13 Züge/h) · dicht (ca. 17) · sehr dicht (ca. 21) |
| Rangierfahrten | aus · an (endende RE abstellen und wieder bereitstellen, nur Hbf) |
| Störungen | keine · selten · normal · häufig |
| Verspätungen | gering · normal · hoch |
| Schichtdauer | 1 · 2 · 3 Stunden |
| Zuglenkung | aus · an (Regelfahrstraßen ins Plangleis automatisch) |
| Gleisbild | Zugpositionen einzeichnen · nur Gleisbelegung wie im ESTW |

Die Auswahl wird im Browser gespeichert.

## Was simuliert wird

- **Gleisbild wie im ESTW (Lupe):** zweigleisige Hauptbahn Altstadt – Bergheim (Rechtsfahrbetrieb, Selbstblock),
  eingleisige Nebenbahn nach Seestadt, 5 Bahnhofsgleise, 15 Weichen, Ein-, Ausfahr- und Selbstblocksignale (Ks-System).
- **Zugstraßen (Start-Ziel-Bedienung):** Freimeldung, Fahrstraßenausschlüsse, Weichenumlauf, Zs 3 (60 km/h über
  abzweigende Weichen), Ks 1 / Ks 2 / Hp 0, Teilfahrstraßenauflösung hinter dem Zug, Fahrstraßenrücknahme mit
  2 Minuten Zeitverschluss bei Annäherung, Fahrstraßenhilfsauflösung (FHT).
- **Fahrphysik:** Zuggattungen mit Länge, Höchstgeschwindigkeit, Anfahr- und Bremsvermögen; Bremskurven auf Signale,
  Halteplätze und Geschwindigkeitswechsel.
- **Fahrplan:** ICE, IC, RE, RB, Güterzüge mit Überholungen, Wenden (Kopfmachen) der Nebenbahn-RB, zufällige Verspätungen.
- **Rangierfahrten** (Hbf): Rangierstraßen mit Sh 1 an Ausfahr- und Gleissperrsignalen (Ls), max. 25 km/h, Abstellen und Bereitstellen mit Führerstandswechsel.
- **Zuglenkung** (optional) stellt Regelfahrstraßen selbsttätig.
- **Zugmeldeverfahren** mit Seestadt: Anbieten, Annehmen, Abmelden, Rückmelden.
- **Störungen und Hilfshandlungen:** Achszählerstörung (AzGrT), Weiche ohne Endlage (Instandhaltung oder örtlich
  sichern mit Handkurbel), Signalstörung, Ersatzsignal Zs 1, schriftlicher Befehl 1 über Zugfunk, Zählwerk.
- **Gefährliche Ereignisse** bei Fehlbedienung: Weiche aufgefahren, Befahren ohne Endlage, Signal überfahren.
- **Bewertung:** Pünktlichkeit (Reisezüge < 6 min), verursachte Verspätung, Gleiswechsel, ausgefallene Halte, Zählwerk.

## Bedienung

| Aktion | Maus | Eingabezeile |
| --- | --- | --- |
| Zugstraße | Startsignal, dann Zielsignal anklicken | `A N3`, `N1 SEESTADT` |
| Fahrstraße auflösen | Signal anklicken → FRT | `FRT A` |
| Ersatzsignal | Signal anklicken → Zs 1 | `ERS A` |
| Weiche umstellen / sperren | Weiche anklicken | `WU W5`, `SP W5` |
| Befehl 1, Zug anbieten | Zugnummer anklicken | – |

Leertaste pausiert, Tasten 1–4 wählen die Zeitraffer 1×/2×/4×/8×.
