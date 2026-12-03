# Stellwerk Neudorf – Fahrdienstleiter-Simulation

Browserspiel: Sie sind Fahrdienstleiter (Fdl) im elektronischen Stellwerk (ESTW) des fiktiven Bahnhofs **Neudorf**
und lenken eine Frühschicht (06:00–09:00) mit rund 40 Zügen.

**Starten:** `index.html` im Browser öffnen – keine Installation, kein Server nötig.

## Einstellungen vor Dienstbeginn

| Einstellung | Auswahl |
| --- | --- |
| Bahnhof | Neudorf (5 Gleise) · Neudorf Hbf (6 Gleise + Abstellanlage mit Gleis 21/22) |
| Fahrplandichte | normal (ca. 13 Züge/h) · dicht (ca. 17) · sehr dicht (ca. 21) |
| Rangierfahrten | aus · an (endende RE abstellen und wieder bereitstellen, Verstärkung kuppeln, nur Hbf) |
| Störungen | keine · selten · normal · häufig · Störungsschicht (alle 3–6 min, bis zu 6 gleichzeitig, auch auf der Strecke) |
| Verspätungen | gering · normal · hoch |
| Schichtdauer | 1 · 2 · 3 Stunden |
| Baustellen & La | aus · an (Langsamfahrstellen, Gleissperrung für Bauarbeiten) |
| Zuglenkung | aus · an (Regelfahrstraßen ins Plangleis automatisch) |
| Stellpult | Stelltisch (Spurplan-Drucktastenstellwerk SpDrS 60 mit Gruppentasten und Zählwerken) · ESTW-Monitor (Lupenbild) |
| Gleisbild | Zugpositionen einzeichnen · nur Gleisbelegung wie im ESTW |

Die Auswahl wird im Browser gespeichert.

## Was simuliert wird

- **Gleisbild wie im ESTW (Lupe):** zweigleisige Hauptbahn Altstadt – Bergheim (Rechtsfahrbetrieb, Selbstblock),
  eingleisige Nebenbahn nach Seestadt, 5 Bahnhofsgleise, 15 Weichen, Ein-, Ausfahr- und Selbstblocksignale (Ks-System).
- **Zugstraßen (Start-Ziel-Bedienung):** Freimeldung, Fahrstraßenausschlüsse, Weichenumlauf, Zs 3 (60 km/h über
  abzweigende Weichen), Ks 1 / Ks 2 / Hp 0, Teilfahrstraßenauflösung hinter dem Zug, Fahrstraßenrücknahme mit
  2 Minuten Zeitverschluss bei Annäherung, Fahrstraßenhilfsauflösung (FHT).
- **Durchrutschweg:** rund 100 m hinter dem Zielsignal jeder Einfahrt, mit Weichenverschluss; Auflösung, wenn der Zug
  30 s steht oder weiterfährt. Belegte oder verschlossene Durchrutschwege verhindern die Einfahrt.
- **Fahrphysik:** Zuggattungen mit Länge, Höchstgeschwindigkeit, Anfahr- und Bremsvermögen; Bremskurven auf Signale,
  Halteplätze und Geschwindigkeitswechsel.
- **Fahrplan:** ICE, IC, RE, RB, Güterzüge mit Überholungen, Wenden (Kopfmachen) der Nebenbahn-RB, zufällige Verspätungen.
- **Rangierfahrten** (Hbf): Rangierstraßen mit Sh 1 an Ausfahr- und Gleissperrsignalen (Ls), max. 25 km/h, Abstellen und Bereitstellen mit Führerstandswechsel,
  Rangierfahrt in ein besetztes Gleis zum Kuppeln einer Verstärkung (Zuglänge wächst, Bremsprobe). Hauptsignale gelten nicht für Rangierfahrten.
- **Zuglenkung** (optional) stellt Regelfahrstraßen selbsttätig.
- **Zugmeldeverfahren** mit Seestadt: Anbieten, Annehmen, Abmelden (durch den Fdl), Rückmelden – mit **Zugmeldebuch**,
  in das jede Meldung eingetragen werden muss (fehlende Einträge nach 3 min sind Mängel).
- **Baustellen & Langsamfahrstellen** (optional): La 70 aus dem La-Verzeichnis, kurzfristig gemeldete La 40, über die
  jeder Zug stehend per schriftlichem Befehl verständigt werden muss, und Gleissperrung für Bauarbeiten auf Anforderung
  des Technisch Berechtigten.
- **Störungen und Hilfshandlungen:** Achszählerstörung (AzGrT), Weiche ohne Endlage (Instandhaltung oder örtlich
  sichern mit Handkurbel), Signalstörung, Ersatzsignal Zs 1, schriftlicher Befehl 1 über Zugfunk, Zählwerk.
- **Gefährliche Ereignisse** bei Fehlbedienung: Weiche aufgefahren, Befahren ohne Endlage, Signal überfahren,
  unverständigt in eine Langsamfahrstelle eingefahren.
- **Bewertung:** Pünktlichkeit (Reisezüge < 6 min), verursachte Verspätung, Gleiswechsel, ausgefallene Halte, Zählwerk,
  Zugmeldebuch-Mängel, verspätete Gleissperrung, ausgefallene Verstärkung.

## Bedienung

| Aktion | Maus | Eingabezeile |
| --- | --- | --- |
| Zugstraße | Startsignal, dann Zielsignal anklicken | `A N3`, `N1 SEESTADT` |
| Fahrstraße auflösen | Signal anklicken → FRT | `FRT A` |
| Ersatzsignal | Signal anklicken → Zs 1 | `ERS A` |
| Weiche umstellen / sperren | Weiche anklicken | `WU W5`, `SP W5` |
| Befehl 1, Befehl Langsamfahrstelle, Zug anbieten | Zugnummer anklicken | – |
| Zugmeldebuch, Abmeldung | Seestadt-Feld rechts: ✎ bzw. „Abmelden“ | – |
| Gleis sperren / Sperre aufheben | Feld „Baustellen & Langsamfahrstellen“ | – |

Leertaste pausiert, Tasten 1–4 wählen die Zeitraffer 1×/2×/4×/8×.
