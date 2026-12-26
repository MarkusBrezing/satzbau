# Satzbau

Trainingstagebuch fürs Fitnessstudio (Geräte nach McFit-Ausstattung, eigene Geräte ergänzbar). Läuft als installierbare Web-App (PWA) auf Android: eigenes Symbol, eigenes Fenster ohne Adressleiste, auch ohne Netz nutzbar. Ohne Konto, ohne Tracking; die Daten bleiben auf dem Gerät – auf Wunsch mit Abgleich über das eigene Google Drive.

App: https://markusbrezing.github.io/satzbau/ · Version 1.7 · [Änderungen](CHANGELOG.md) · [Datenschutz](datenschutz.html)

## Funktionen

- Trainingspläne (Plan A/B) mit Startvorschlag fürs Gewicht (doppelte Progression), Plan-Farbe und Kürzel
- Trainingsverlauf mit Aufbau- und Erholungsphasen (Vorlagen 3 + 1, 4 + 1, 6 + 1 oder eigene Einteilung), Erholung einschieben oder Phase überspringen
- Satzeingabe mit +/−-Knöpfen, Pausen-Countdown (je Übungsart oder je Gerät einstellbar)
- Bildschirm bleibt im laufenden Training an
- Ampel je Übung: Auf Kurs, Stagniert, Hinter Plan
- Verlaufsdiagramme je Übung (1RM geschätzt, Topgewicht, Volumen)
- Körpergewicht mit Verlauf
- Übersicht mit drei Kernübungen, Wochen- und Monatsansicht (Plan-Farben, mehrere Trainings pro Tag, Erholungsphasen schraffiert), einstellbare Trainingstage
- Eigene Geräte anlegen, bearbeiten, ausblenden und löschen; Stammdaten je Gerät: Name, Muskelgruppe, Geräte-Nr., Sitzeinstellung, Schrittweite, Wiederholungsbereich, Pause, Notiz, Kernübung
- Abgeschlossene Trainings nachträglich bearbeiten (Sätze, Datum, Dauer, Übungen)
- Plausibilitätsprüfung für Gewicht und Wiederholungen (Rückfrage bei ungewöhnlichen Werten)
- Import aus Strong (CSV), Sicherung und Wiederherstellung (JSON), Export als CSV für Excel
- Optional: Abgleich über das eigene Google Drive (mehrere Geräte, Handywechsel) und Trainingspläne von Claude übernehmen

## 1. Auf GitHub Pages veröffentlichen

1. Neues Repository auf GitHub anlegen (z. B. `satzbau`) und diese Dateien hochladen oder pushen (siehe unten).
2. Im Repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch `main`, Ordner `/ (root)`, speichern.
3. Nach ein bis zwei Minuten ist die App unter `https://<benutzername>.github.io/<repository>/` erreichbar.

## 2. Auf Android installieren

1. Die Adresse in **Chrome** öffnen und einmal kurz benutzen.
2. Menü (⋮) → **App installieren** (manchmal „Zum Startbildschirm hinzufügen“ → „Installieren“).
3. Satzbau liegt jetzt wie jede andere App in der App-Liste und auf dem Startbildschirm und öffnet sich ohne Browser-Leiste.
4. Langes Drücken auf das Symbol zeigt Schnellzugriffe: Training, Übersicht, Verlauf.

Erscheint nur „Verknüpfung hinzufügen“ statt „App installieren“, die Seite einmal neu laden und über `https://` öffnen. Die App muss über die GitHub-Pages-Adresse geladen sein, nicht aus einer lokalen Datei.

## Daten und Sicherung

- Alle Daten liegen **nur im Browser dieses Geräts**: in der Browser-Datenbank IndexedDB („satzbau“), zusätzlich als Spiegelkopie in `localStorage` („kraftbuch.v1“). Ohne IndexedDB arbeitet die App nur mit `localStorage`. Es gibt keinen Server des Betreibers. Abgleich zwischen Geräten nur über das eigene Google Drive (siehe unten).
- Beim ersten Start von Version 1.4 oder neuer werden vorhandene Daten aus `localStorage` automatisch in die Datenbank übernommen; der alte Stand bleibt unter „kraftbuch.v1.vor-1.4“ erhalten.
- Unter **Daten** zeigt die App Speicherart, dauerhaften Speicher, belegten Platz und die letzte Sicherung. Fehlt eine Sicherung, erinnert der Startbildschirm daran.
- Löscht man in Chrome die Website-Daten (oder entfernt die App samt Daten), sind die Trainings weg. Deshalb regelmäßig unter **Daten → Sicherung (JSON)** exportieren. Die Datei landet im Ordner „Downloads“.
- Wiederherstellen oder auf ein neues Handy übertragen: **Daten → Sicherung einspielen**.
- **Umzug aus dem Claude-Artefakt:** Dort unter „Daten“ die Sicherung (JSON) exportieren und in der GitHub-Version einspielen.
- Die Schriftarten Barlow und Barlow Condensed liegen im Ordner `fonts/` (SIL Open Font License, siehe `fonts/OFL.txt`). Ohne Drive-Verbindung lädt die App nichts von fremden Servern.
- **Alle Daten löschen:** Daten → „Alle Daten auf diesem Gerät löschen“ (zweifache Rückfrage).

## Google Drive und Claude (ab 1.6)

- **Daten → „Mit Google Drive verbinden“**, Google-Konto wählen, zustimmen. Die App legt in „Meine Ablage“ den Ordner **Satzbau** mit `satzbau.json` und dem Unterordner **Eingang** an. Auf jedem weiteren Gerät genauso verbinden.
- Abgeglichen wird beim Beenden eines Trainings, beim Antippen der Statusanzeige oben rechts und mit „Jetzt abgleichen“. Die Google-Anmeldung gilt etwa eine Stunde; danach holt die App den Abgleich beim nächsten Antippen nach.
- **Sicherungskopien (ab 1.7):** Nach jedem beendeten Training kommt eine vollständige Kopie nach `Satzbau/Sicherungen` (`satzbau-JJJJ-MM-TT-HHMM.json`). Kopien älter als 30 Tage wandern in den Drive-Papierkorb, die neuesten drei bleiben immer. Zurückholen: Datei in Drive herunterladen, dann **Daten → Sicherung einspielen**.
- **Claude** (mit verbundenem Google Drive) kann `satzbau.json` lesen und neue Pläne als Datei in `Satzbau/Eingang` ablegen. In der App den Schalter „Pläne von Claude übernehmen“ einschalten; Vorschläge erscheinen beim Abgleich mit Vorschau und werden nur nach „Übernehmen“ übernommen. Format: [docs/CLAUDE-PLAENE.md](docs/CLAUDE-PLAENE.md).
- Erscheint „App nicht überprüft“: Erweitert → Weiter zu Satzbau (solange die App bei Google im Testmodus ist).
- Trennen: Daten → „Drive trennen“; Kopie löschen: „Daten in Drive löschen“.

**Einrichtung (einmalig, Betreiber):** Google-Cloud-Projekt mit Drive API, OAuth-Client „Webanwendung“ mit Ursprung `https://markusbrezing.github.io`, Bereiche `drive.file` und `drive.readonly`, Client-ID in `index.html` bei `GOOGLE_CLIENT_ID` eintragen. Einzelheiten: [docs/F7-DRIVE-ABGLEICH-PLAN.md](docs/F7-DRIVE-ABGLEICH-PLAN.md).

## Lokal entwickeln (z. B. Linux Mint)

```bash
git clone <repository-url>
cd satzbau
python3 -m http.server 8000
# im Browser: http://localhost:8000
```

Der Service Worker funktioniert nur über `http://localhost` oder `https://`, nicht über `file://`. Ohne Service Worker läuft die App trotzdem, nur eben nicht offline.

### Neues Repository aus diesen Dateien anlegen

```bash
cd satzbau
git init
git add .
git commit -m "Satzbau: erste Version"
git branch -M main
git remote add origin https://github.com/<benutzername>/<repository>.git
git push -u origin main
```

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | die ganze App (HTML, CSS, JavaScript in einer Datei) |
| `datenschutz.html` | Datenschutzerklärung |
| `fonts/` | Schriften (WOFF2) und Lizenz `OFL.txt` |
| `manifest.webmanifest` | Installation auf Android (Name, Icons, Farben, Schnellzugriffe) |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `icons/` | App-Symbole (PNG und SVG) |
| `.nojekyll` | sagt GitHub Pages, die Dateien unverändert auszuliefern |
| `docs/PROGRAMMSTRUKTUR.md` | Aufbau des Codes, Datenmodell, Abläufe, Erweiterungspunkte |
| `docs/FEHLENDE-FUNKTIONEN.md` | offene Funktionen mit Ist-Stand, Soll und Umsetzungsidee |

## Updates

Der Service Worker holt eigene Dateien zuerst aus dem Netz und nutzt den Cache nur ohne Verbindung. Eine neue Version erscheint daher beim nächsten Öffnen mit Internet. Sieht die App nach einem Update veraltet aus, einmal schließen und neu öffnen. Ändert sich die Dateiliste (neue Icons, Schriften o. ä.), in `sw.js` die Liste `SHELL` anpassen und den Namen `CACHE` hochzählen (derzeit `satzbau-v5`).

## Hinweis zum Cloud-Speicher

Der frühere Abgleich über die Datenbank des Claude-Artefakts ist seit 1.6 entfernt; die Statusanzeige oben zeigt „Nur auf diesem Gerät“ oder den Stand des Drive-Abgleichs.
