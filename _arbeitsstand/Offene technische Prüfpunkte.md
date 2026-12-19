# Offene technische Prüfpunkte

Stand: 14.12.2026 · Beide Punkte sind von Denise selbst zu prüfen. Die Datenschutzerklärung wird erst danach entsprechend ergänzt oder bestätigt.

## Prüfpunkt 1: Wie sind die Kursvideos in Alfima eingebettet?

**Warum:** § 17 der Datenschutzerklärung sagt, dass Kursvideos in der Alfima-Lernumgebung über Loom bereitgestellt werden. § 12 sagt, dass Videos aus Google Drive auf den selbst erstellten Websites nicht eingebettet werden. Für die Alfima-Kurse ist bisher nicht abschließend bestätigt, ob dort wirklich nur Loom genutzt wird oder ob einzelne Lektionen auch Videos aus Google Drive, YouTube oder von Alfima selbst enthalten.

**So prüfst du:**

1. Öffne in Alfima jeden Kurs, zum Beispiel „Der Content-Schlüssel“ und „The Confidence Code“, und gehe jede Lektion mit Video durch.
2. Schau im Bearbeitungsmodus, woher das Video kommt: ein Loom-Link (`loom.com/…`), ein Google-Drive-Link (`drive.google.com/…`), ein YouTube-Link oder ein direkt in Alfima hochgeladenes Video.
3. Trage es in die Tabelle ein.

| Kurs | Lektion | Videoquelle (Loom / Google Drive / YouTube / Alfima-Upload) |
|---|---|---|
| | | |

**Danach zu entscheiden:**

- **Nur Loom:** § 17 bleibt so.
- **Videos von Alfima selbst:** Das deckt § 6 ab, ein kurzer Hinweis kann aber sinnvoll sein.
- **Google Drive oder YouTube:** § 12 bzw. § 13 müssen um die Einbettung in Alfima-Kursen ergänzt werden.

## Prüfpunkt 2: Setzt das eingebettete Alfima-Formular Cookies? – getestet am 14.12.2026

**Durchgeführt von Denise** auf der öffentlichen Vorschau https://denise-wahl.github.io/core-conflict-v2-preview.html in einer frischen Inkognito-Sitzung.

**Ergebnisse:**

- Sowohl bei blockierten als auch bei zugelassenen Drittanbieter-Cookies waren beim eingebetteten Alfima-Formular keine gespeicherten Cookies sichtbar, auch nicht nach vollständigem Laden des Formulars.
- Der lokale Speicher (Local Storage) von Alfima war leer.
- Nach dem Absenden leitet das Formular auf die Bestätigungsseite von Alfima weiter. Dort erscheint das Cookie-Banner von Alfima.
- Vor der Cookie-Auswahl waren dort nur zwei offenbar technische Cookies sichtbar: `alfima_session` und `XSRF-TOKEN`.
- Nach „Alle ablehnen“ kam nur ein mutmaßlicher Cookie zur Speicherung der Cookie-Entscheidung hinzu.
- In den getesteten Schritten waren keine Marketing- oder Statistik-Cookies sichtbar.
- Die ursprünglichen Browser-Einstellungen wurden anschließend wiederhergestellt.

**Einordnung:** Der Test gilt für die getesteten Schritte, den getesteten Browser und den Stand vom 14.12.2026. Er ist kein Nachweis, dass Alfima nie Tracking einsetzt, und keine Bestätigung vollständiger Datenschutzkonformität. Andere Browser, spätere Änderungen bei Alfima oder Server-seitige Verarbeitung wurden nicht geprüft.

**Folge für die Datenschutzerklärung:** § 18 im Arbeitszweig wurde präzisiert. Das Formular wird direkt von Alfima geladen, dabei wird die IP-Adresse übermittelt. Bei der Prüfung (Stand Dezember 2026) hat das Formular selbst keine Cookies und keine Local-Storage-Einträge angelegt. Auf der Bestätigungsseite gelten Cookie-Banner und Cookie-Angaben von Alfima. Die dort genannten Cookies (`alfima_session`, `XSRF-TOKEN`, `cc_cookie_…`) passen zu den Beobachtungen und bleiben unverändert.

## Tests vor der Veröffentlichung

Getestet von Claude im Arbeitszweig mit lokalem Server: Weiterleitungen, Zwei-Klick-Lösung, keine Einbindung von Google Tag Manager, Google Fonts, ActiveCampaign, Calendly oder jsdelivr; Design nach Umstellung auf lokale Schriften pixelgleich.

Getestet von Denise am 14.12.2026 auf den öffentlichen Vorschauseiten:

- The NETWORK Code: Design auf Desktop und Mobil freigegeben, YouTube-Video funktioniert, Weiterleitung zur Alfima-Terminbuchung funktioniert. Trainingsdauer auf 65 Minuten korrigiert.
- The Core Conflict: eingebettetes Alfima-Formular funktioniert, Anmeldung mit neuer Test-E-Mail-Adresse erfolgreich, Double-Opt-in-Mail kommt an, Bestätigungsbutton funktioniert. Die Weiterleitung führt derzeit auf coreconflicttest.html und wird später in Alfima angepasst.
- Alfima-Cookies: siehe Prüfpunkt 2.

Noch offen: Prüfpunkt 1 (Kursvideos in Alfima).
