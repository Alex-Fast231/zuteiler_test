# Doku-Zuordnung

Testtool für FaSt: Alte Behandlungsdoku, die vor der App entstanden ist, wird eingefügt und pro Patient nach Datum sortiert.

## Bedienung

1. Bei **Liste einfügen** die Notizen reinkopieren. Die Reihenfolge ist egal.
2. **Einordnen** drücken.
3. Rechts erscheint pro Patient eine Liste, nach Datum sortiert.

Diese Schreibweisen werden erkannt, auch gemischt:

```
Meier 2.5. Gangschule Rollator
Huber, 3.5.2026, Transfer Bett–Stuhl
12.5.; Frau Meier; Treppe 6 Stufen
Schmid 8.5., 15.5. Atemtherapie

Frau Weber
4.5. Mobilisation
11.5. Gehen am Rollator
```

- Steht der Name allein in einer Zeile, gehören die folgenden Datumszeilen zu diesem Patienten.
- Mehrere Daten in einer Zeile erzeugen je einen Eintrag mit derselben Doku.
- Fehlt das Jahr, gilt das Jahr aus „Jahr ergänzen“.
- „Frau Meier“, „Fr. Meier“ und „Meier“ landen beim selben Patienten.
- Doppelte Einträge (gleicher Patient, gleiches Datum, gleiche Doku) werden übersprungen.

Über **Einzeln** kann man außerdem einzelne Einträge erfassen oder bearbeiten. Ausgeben lässt sich die Übersicht mit **Drucken / PDF**, **CSV herunterladen** (öffnet in Excel) und **Übersicht kopieren**.

## Technik

- Eine einzige Datei `index.html`, kein Build, kein Server.
- Gespeichert wird im `localStorage` des Browsers unter dem Schlüssel `fast-zuordnung-v1`. Die Daten verlassen das Gerät nicht.
- Läuft auf GitHub Pages: Settings → Pages → Branch `main`, Ordner `/ (root)`.

## Hinweis Datenschutz

Das ist ein Test. Für echte Patientendaten sollte das Tool später in die FaSt-Doku-App oder auf den eigenen Strato-Webspace wandern.
