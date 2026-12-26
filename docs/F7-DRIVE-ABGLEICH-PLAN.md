# F7 – Abgleich über Google Drive (Satzbau 1.6) – Plan

Grundlage: Konzept `~/satzbau-daten/Satzbau_Variante_B.docx`, Stand Code 1.5.1.
Die App bleibt lokal (IndexedDB). Wer will, verbindet sein Google-Konto; die App gleicht dann die Datei `satzbau.json` im Ordner **„Satzbau“** des eigenen Drive ab.

**Änderung gegenüber dem Konzept:** Claude soll Trainingspläne auslesen und erstellen können (über den Google-Drive-Zugang in Claude). Der versteckte App-Ordner (`appDataFolder`) ist für Claude unsichtbar. Deshalb:
- Daten liegen sichtbar in `Satzbau/satzbau.json`, Bereich `drive.file` statt `drive.appdata` (die App sieht nur Dateien, die sie selbst angelegt hat).
- Claude kann in Drive Dateien lesen und **neu anlegen**, aber bestehende nicht ändern. Neue Pläne legt Claude deshalb als eigene Datei im Unterordner `Satzbau/Eingang` ab.
- Damit die App Claudes Dateien sieht, braucht sie zusätzlich Lesezugriff (`drive.readonly`). Der wird **nur** angefragt, wenn „Pläne von Claude übernehmen“ eingeschaltet wird, und die App liest damit nur den Ordner `Satzbau/Eingang`.

## 1. Was Markus einmalig einrichtet (Google Cloud)

1. https://console.cloud.google.com → neues Projekt **Satzbau**.
2. **APIs und Dienste → Bibliothek → Google Drive API → Aktivieren.**
3. **Google Auth Platform → Branding** (früher „OAuth-Zustimmungsbildschirm“): App-Name „Satzbau“, Support-E-Mail, Startseite `https://markusbrezing.github.io/satzbau/`, Datenschutz `https://markusbrezing.github.io/satzbau/datenschutz.html`, autorisierte Domain `markusbrezing.github.io`.
4. **Zielgruppe:** Extern, Status **Test**, eigenes Google-Konto als **Testnutzer** eintragen.
5. **Datenzugriff:** die Bereiche `https://www.googleapis.com/auth/drive.file` und `https://www.googleapis.com/auth/drive.readonly` hinzufügen.
6. **Clients → Client erstellen → Webanwendung**, autorisierte JavaScript-Ursprünge:
   - `https://markusbrezing.github.io`
   - `http://localhost:8765` (für den Test auf dem Mint-Rechner vor dem Veröffentlichen)
   Keine Weiterleitungs-URIs nötig.
7. Die **Client-ID** (`….apps.googleusercontent.com`) an Claude geben. Sie ist nicht geheim. Das Client-Secret wird nicht gebraucht und nicht weitergegeben.

Später, für fremde Nutzer: Zielgruppe auf „In Produktion“ stellen (siehe Abschnitt 7). `drive.readonly` ist ein „eingeschränkter“ Bereich: Im Testmodus für dich kein Problem, für eine öffentliche Version wäre eine Sicherheitsprüfung nötig – dort bliebe die Claude-Funktion ausgeschaltet bzw. ausgebaut, der Abgleich selbst kommt mit `drive.file` aus.

## 2. Datenmodell – was fehlt heute

| Heute (1.5.1) | Neu in 1.6 |
|---|---|
| Training hat `end`, nach Bearbeiten `edited` | Änderungszeit `ts = edited ‖ end` reicht; laufendes Training (`S.active`) wird nicht abgeglichen |
| `S.deleted = {id: true}`, nur mit Artefakt-Cloud gesetzt | `S.geloescht = {id: Zeitpunkt}` immer gesetzt; Vermerke älter als 365 Tage werden entfernt |
| `S.meta` ohne Änderungszeiten | `S.meta.stand = {plaene, einstellungen, geraete:{id:ts}, koerper:{datum:ts}}`, gesetzt in `metaChanged()` bzw. den Setzern; gelöschte Körpergewichte als Vermerk `koerper:{datum:-ts}` |
| `S.pending`, `S.metaDirty` für Artefakt-Cloud | `S.drive = {verbunden, letzterAbgleich, offen}` (lokal, nicht in Drive) |

Bestehende Daten ohne Zeitstempel bekommen beim ersten Start von 1.6 den Wert 0 (= älter als alles).

## 3. Zusammenführen (`mergeDrive(lokal, drive)`)

- **Trainings:** Vereinigung nach ID; bei gleicher ID gewinnt das jüngere `ts`. Ein Lösch-Vermerk gewinnt, wenn er jünger als das Training ist.
- **Pläne** (Liste inkl. Reihenfolge und Farben): als Ganzes, jüngeres `stand.plaene` gewinnt.
- **Einstellungen** (Pausen, Kernübungen, Trainingstage, Trainingsverlauf/Zyklus): als Ganzes, jüngeres `stand.einstellungen` gewinnt.
- **Geräte:** je Geräte-ID, jüngere Änderung gewinnt.
- **Körpergewicht:** je Datum, jüngerer Eintrag oder Lösch-Vermerk gewinnt.
- Danach Bestwerte neu berechnen (`recomputePrs`) und Plan-Farben prüfen.
- Reine Funktion ohne Seiteneffekte, damit sie getrennt testbar ist.

## 4. Drive-Baustein (im Code eigener Abschnitt „Drive-Abgleich“)

- **Anmeldung:** Google Identity Services, Token-Modell (`google.accounts.oauth2.initTokenClient`), Grundbereich `drive.file`; `drive.readonly` nachträglich (inkrementell) nur für den Claude-Eingang.
  Das Skript `https://accounts.google.com/gsi/client` wird **erst nach dem Tipp auf „Mit Google Drive verbinden“** geladen. Ohne Verbindung spricht die App weiterhin mit keinem fremden Server.
- **Token:** nur im Arbeitsspeicher, ca. 1 Stunde gültig, nie gespeichert. Ein neues Token wird nur bei einer Nutzeraktion angefordert (Popup-Blocker); nach erteilter Zustimmung erscheint das Google-Fenster nur kurz.
- **Drive REST v3 per `fetch`**, keine Bibliothek:
  - Ordner `Satzbau` und `Satzbau/Eingang` anlegen bzw. wiederfinden (ID lokal gemerkt)
  - suchen: `GET files?q=name='satzbau.json' and '<ordner>' in parents and trashed=false`
  - lesen: `GET files/{id}?alt=media`
  - anlegen: `POST upload/drive/v3/files?uploadType=multipart` mit `parents:['<ordner Satzbau>']`
  - schreiben: `PATCH upload/drive/v3/files/{id}?uploadType=media`
  - löschen: `DELETE files/{id}`; trennen: `google.accounts.oauth2.revoke`
- **Ablauf eines Abgleichs:** Datei lesen → zusammenführen → lokal speichern → Datei zurückschreiben (nur wenn sich etwas geändert hat).
- **Dateiinhalt:** `{app:'satzbau', format:2, appVersion, geraet, gespeichert, meta, workouts, geloescht, katalog}` (wie die JSON-Sicherung plus Vermerke). `katalog` = Liste aller verfügbaren Geräte `{id, name, gruppe, typ, schritt, repMin, repMax}`, damit Claude Pläne mit gültigen Geräte-IDs bauen kann. Ein Import der Drive-Datei als Sicherung bleibt möglich.

## 4a. Claude-Schnittstelle

**Auslesen:** Claude sucht in Drive `satzbau.json` im Ordner `Satzbau` und liest Pläne (`meta.templates`), Trainings, Körpergewicht, Trainingsverlauf und Katalog.

**Erstellen/Ändern:** Claude legt in `Satzbau/Eingang` eine Datei `plan-<datum>-<kurzname>.json` an:

```json
{"app":"satzbau","art":"plaene","format":1,"erstellt":"2026-12-18T10:00:00Z","von":"Claude",
 "hinweis":"Kurzbegründung, wird in der App angezeigt",
 "plaene":[{"id":"optional – vorhandene ID = Plan ersetzen","name":"Plan C – Oberkörper","farbe":3,"kuerzel":"C",
   "items":[{"ex":"<Geräte-ID aus katalog>","sets":3,"repMin":8,"repMax":12}]}]}
```

Beim nächsten Abgleich mit eingeschaltetem Claude-Eingang findet die App neue Dateien und zeigt **„Claude schlägt 1 Plan vor“** mit Vorschau (Übungen, Sätze, Wdh., Hinweis) und den Knöpfen **Übernehmen / Verwerfen**. Unbekannte Geräte-IDs werden über den Namen zugeordnet oder als Fehler angezeigt; nichts wird ungefragt übernommen.
Erledigte Datei-IDs merkt sich die App in `satzbau.json` (`eingangErledigt`), damit ein zweites Gerät nicht noch einmal fragt. Löschen kann die App Claudes Dateien nicht (nur Lesezugriff) – Claude bzw. du räumen `Eingang` bei Bedarf auf.

**Anleitung für Claude:** `docs/CLAUDE-PLAENE.md` beschreibt Ordner, Format, Katalog und Regeln (doppelte Progression, Wdh.-Bereiche, Farben 1–6). Dazu ein Eintrag in Claudes Gedächtnis, damit eine neue Unterhaltung sofort weiß, wie es geht.

## 5. Wann abgeglichen wird

| Auslöser | Verhalten |
|---|---|
| „Mit Google Drive verbinden“ | Zustimmung, Datei anlegen oder vorhandene mit lokalen Daten zusammenführen, Ergebnis melden („12 Trainings aus Drive übernommen“) |
| Training beenden | lokal speichern, dann Abgleich (Tipp = Nutzeraktion für das Token) |
| Training bearbeiten/löschen, Plan/Gerät ändern | lokal speichern, Status „Wird nachgeholt“; Abgleich sofort, wenn noch ein gültiges Token da ist |
| Antippen der Statusanzeige oben / „Jetzt abgleichen“ unter Daten | Abgleich |
| App-Start / zurück in die App mit gültigem Token | Abgleich im Hintergrund (holt Änderungen vom anderen Gerät) |
| Kein Netz | „Wird nachgeholt“, nächster Auslöser versucht es erneut |

## 6. Oberfläche

- **Statusanzeige oben** (heute `#sync`): „Nur auf diesem Gerät“ / „Drive: gespeichert 14:32“ / „Wird nachgeholt“ / „Drive-Fehler“; antippbar = jetzt abgleichen.
- **Daten → neuer Kasten „Google Drive“:** Verbinden; wenn verbunden: letzter Abgleich, „Jetzt abgleichen“, Schalter **„Pläne von Claude übernehmen“**, „Drive trennen“, „Daten in Drive löschen“ (mit Rückfrage).
- Sicherungserinnerung entfällt, solange Drive verbunden und der letzte Abgleich höchstens 14 Tage alt ist.
- Hilfetexte für Popup-Blocker und „App nicht überprüft“ (Erweitert → Weiter zu Satzbau).

## 7. Datenschutz, Doku, Version

- `datenschutz.html`: Abschnitt Google-Anmeldung und Drive (Zweck, Bereiche `drive.file` und optional `drive.readonly`, Datenfluss nur Gerät ↔ eigenes Drive, Google als Verantwortlicher für die Anmeldung, Trennen und Löschen). Vorher Prüfung durch Markus.
- Datenschutz-Text in der App (Zeile „Satzbau speichert alles nur auf diesem Gerät …“) anpassen.
- README (Funktionen, Abschnitt „Drive-Abgleich einrichten“), CHANGELOG 1.6, `FEHLENDE-FUNKTIONEN.md` (F7 ✅), `PROGRAMMSTRUKTUR.md`.
- `APP_VERSION = '1.6'`, Service Worker `satzbau-v6`. Der Service Worker greift bei fremden Adressen schon heute nicht ein, Google-Aufrufe werden also nicht zwischengespeichert.
- Später (Markus): für fremde Nutzer Zielgruppe „In Produktion“; `drive.file` ist nicht sensibel (Markenprüfung wenige Tage), `drive.readonly` bräuchte eine Sicherheitsprüfung (siehe Abschnitt 1).

## 8. Tests

1. **Zusammenführen** automatisch (Node-Skript, ohne Browser): neue/geänderte/gelöschte Trainings auf beiden Seiten, Pläne, Geräte, Körpergewicht, alte Daten ohne Zeitstempel.
2. **Drive-Ablauf** im Browser (Playwright) gegen eine nachgebaute Drive-API: Verbinden, Beenden, Offline, Fehler, Trennen, Löschen, Claude-Eingang (gültig, unbekanntes Gerät, kaputte Datei, schon erledigt).
3. **Echt** auf dem Mint-Rechner unter `http://localhost:8765` mit deinem Google-Konto.
4. Nach dem Veröffentlichen: Handy + Mint-Browser gegeneinander (Training auf dem Handy, Löschen am PC, beide abgleichen).
5. Claude-Rundweg: Claude liest `satzbau.json` und fasst die Pläne zusammen, legt einen Plan in `Eingang` ab, Übernahme in der App, Plan erscheint beim nächsten Lesen.

## 9. Reihenfolge

1. Datenmodell + Zeitstempel + Umstellung bestehender Daten
2. `mergeDrive` + Tests
3. Drive-Baustein + Oberfläche + Status
4. Claude-Eingang + `docs/CLAUDE-PLAENE.md`
5. Datenschutz, Doku, Version
6. Test mit nachgebauter API, dann echter Test mit Client-ID (Abschnitt 1 muss bis hier erledigt sein)
7. Veröffentlichen mit `~/bin/satzbau-veroeffentlichen.sh` – erst nach deinem OK, ein Commit

## 10. Entschieden

- Alter Cloud-Code des Claude-Artefakts (`initCloud`, `pull`, `push`, `COL`, F14) wird in 1.6 entfernt; Drive ersetzt ihn, Claude greift über Drive zu.
- Daten sichtbar im Drive-Ordner `Satzbau` statt im versteckten App-Ordner, damit Claude sie lesen kann.
