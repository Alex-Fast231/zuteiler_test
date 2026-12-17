# Doku-Zuordnung

Testtool für FaSt: Alte Behandlungsdoku, die vor der App entstanden ist, wird eingefügt und pro Patient nach Datum sortiert.

## Bedienung

1. Patient eintragen.
2. Ein oder mehrere Daten mit Komma eintragen, z. B. `2.5., 6.5., 12.5.`. Fehlt das Jahr, gilt das Jahr aus „Jahr ergänzen“.
3. Doku eintragen und **Eintragen** drücken.

Rechts erscheint pro Patient eine Liste, nach Datum sortiert. „Frau Meier“, „Fr. Meier“ und „Meier“ landen beim selben Patienten. Doppelte Einträge werden übersprungen. Einträge lassen sich bearbeiten und löschen.

Ausgeben lässt sich die Übersicht mit **Drucken / PDF**, **CSV herunterladen** (öffnet in Excel) und **Übersicht kopieren**.

## Testmodus (nur vorübergehend)

Mit dem Haken „Testmodus“ werden die Maßnahmen (mit Komma getrennt) zufällig auf die eingetragenen Daten verteilt, genau eine pro Datum. Das ist nur zum Erzeugen von Testdaten gedacht. Solche Einträge tragen die Markierung „Test“ und lassen sich mit **Testdaten löschen** auf einmal entfernen. Die Funktion wird vor dem echten Einsatz wieder ausgebaut.

## Technik

- Eine einzige Datei `index.html`, kein Build, kein Server.
- Gespeichert wird im `localStorage` des Browsers unter dem Schlüssel `fast-zuordnung-v1`. Die Daten verlassen das Gerät nicht.
- Läuft auf GitHub Pages: Settings → Pages → Branch `main`, Ordner `/ (root)`.

## Hinweis Datenschutz

Das ist ein Test. Für echte Patientendaten sollte das Tool später in die FaSt-Doku-App oder auf den eigenen Strato-Webspace wandern.
