# Satzbau – Trainingspläne mit Claude lesen und erstellen

Gilt ab Satzbau 1.6 mit eingeschaltetem Drive-Abgleich. Claude greift über den Google-Drive-Zugang in Claude zu (Connector „Google Drive“). Dieser kann Dateien **lesen** und **neu anlegen**, aber den Inhalt bestehender Dateien nicht ändern. Deshalb:

- **Lesen:** `Satzbau/satzbau.json` (Meine Ablage → Satzbau)
- **Schreiben:** immer eine **neue** Datei im Ordner `Satzbau/Eingang`. Die App zeigt sie beim nächsten Abgleich als Vorschlag an; übernommen wird nur nach „Übernehmen“.

`satzbau.json` nie neu anlegen oder ersetzen – die App schreibt sie selbst.

Ab 1.7 liegen in `Satzbau/Sicherungen` außerdem vollständige Kopien, je beendetem Training eine: `satzbau-JJJJ-MM-TT-HHMM.json` (Ortszeit, der Name sortiert nach Datum; `art: "sicherung"`, `exportedAt`, `meta`, `workouts`, `katalog` mit demselben Aufbau wie unten). Für frühere Stände diese lesen, für den aktuellen Stand `satzbau.json`.

## 1. Auslesen

1. In Drive nach `satzbau.json` suchen (Titel `satzbau.json`, Ordner `Satzbau`). Bei mehreren Treffern die im Ordner `Satzbau` nehmen, der den Unterordner `Eingang` enthält.
2. Inhalt mit `download_file_content` holen (JSON, base64).
3. Aufbau:

| Feld | Inhalt |
|---|---|
| `appVersion`, `gespeichert` | Version der App, Zeitpunkt des letzten Abgleichs |
| `meta.templates[]` | Pläne: `{id, name, farbe 1–6, kurz, items:[{ex, sets, repMin, repMax, startKg?}]}` in der Reihenfolge der App |
| `meta.exercises{id}` | Abweichungen je Gerät: `name`, `group`, `typ`, `geraetNr`, `einstellung`, `schritt`, `repMin`, `repMax`, `pause`, `notiz`, `hidden` |
| `meta.kern[]` | bis zu 3 Kernübungen (Geräte-IDs) |
| `meta.planTage[]` | Trainingstage, 0 = Sonntag … 6 = Samstag |
| `meta.zyklus` | Trainingsverlauf: `aktiv`, `start`, `phasen[{name, typ aufbau/erholung, wochen, gewichtFaktor, saetzeFaktor}]` |
| `meta.body[]` | Körpergewicht `{d: 'JJJJ-MM-TT', kg}` |
| `workouts[]` | abgeschlossene Trainings, neueste zuerst: `{id, name, templateId, start, end (ms), phase, exercises:[{ex, repMin, repMax, sets:[{kg, reps, warm?}]}], prs[]}` |
| `katalog[]` | **alle** Geräte, die die App kennt: `{id, name, gruppe, typ, schritt, repMin, repMax, eigenes?, ausgeblendet?}` |
| `deleted`, `stand`, `eingang` | interne Verwaltung (Lösch-Vermerke, Änderungszeiten, erledigte Vorschläge) – ignorieren |

Gewichte in kg, Zeiten als Millisekunden seit 1970.

## 2. Plan erstellen oder ändern

Neue Datei im Ordner `Satzbau/Eingang` anlegen (`create_file` mit `parentId` = ID von `Eingang`, `contentMimeType: application/json`, `disableConversionToGoogleType: true`). Dateiname: `plan-JJJJ-MM-TT-<kurzname>.json`.

```json
{
  "app": "satzbau",
  "art": "plaene",
  "format": 1,
  "erstellt": "2026-12-18T10:00:00Z",
  "von": "Claude",
  "hinweis": "Ein bis drei Sätze Begründung – erscheint in der App über dem Vorschlag.",
  "plaene": [
    {
      "name": "Plan C – Oberkörper",
      "farbe": 3,
      "kuerzel": "C",
      "items": [
        {"ex": "latzug_breit", "sets": 3, "repMin": 8, "repMax": 12, "startKg": 35},
        {"ex": "brustpresse",  "sets": 3, "repMin": 8, "repMax": 12}
      ]
    },
    {
      "id": "plan-b",
      "name": "Plan B",
      "items": [{"ex": "beinpresse", "sets": 3, "repMin": 10, "repMax": 15}]
    }
  ]
}
```

Regeln:

- `ex` = Geräte-ID aus `katalog`. Ein Name aus dem Katalog wird ebenfalls erkannt; Unbekanntes lässt die App weg und meldet es.
- `id` angeben = vorhandenen Plan **ersetzen** (Name, Übungen, ggf. Farbe/Kürzel). Ohne `id` = **neuer** Plan.
- Grenzen: `sets` 1–10, `repMin`/`repMax` 1–50, höchstens 20 Übungen je Plan und 10 Pläne je Datei. `farbe` 1–6 optional (sonst vergibt die App eine freie), `kuerzel` höchstens 3 Zeichen.
- `startKg` (ab 1.8, freiwillig) = Startgewicht in kg, Zahl über 0 bis 500. Es gilt, bis es ein Aufbautraining desselben Plans oder mit demselben Wiederholungsbereich gibt. Ältere Versionen lassen es weg, deshalb vorher `appVersion` prüfen. Beim Ersetzen eines Plans vorhandene `startKg` wieder mitgeben, sonst entfallen sie.
- Danach schlägt die App die Gewichte selbst vor (doppelte Progression: Wiederholungen bis `repMax` steigern, dann Gewicht um die Schrittweite des Geräts erhöhen).
- Ausgeblendete Geräte (`ausgeblendet: true`) nur verwenden, wenn ausdrücklich gewünscht – sie stehen im Studio vermutlich nicht zur Verfügung.
- Eine Datei je Vorschlag. Erledigte Dateien bleiben in `Eingang` liegen (die App merkt sich die Datei-ID); aufräumen kann der Nutzer in Drive.

## 3. Ablauf in der App

1. Daten → Google Drive → Schalter „Pläne von Claude übernehmen“ (einmalig; Google fragt nach Lesezugriff).
2. Beim nächsten Abgleich (Training beenden, Statusanzeige oben antippen oder „Jetzt abgleichen“) erscheint „Claude schlägt … vor“ mit Vorschau.
3. „Übernehmen“, „Verwerfen“ oder „Später“. Übernommene Pläne gehen mit dem nächsten Abgleich in `satzbau.json` und auf alle Geräte.
