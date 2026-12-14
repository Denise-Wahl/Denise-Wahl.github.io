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

## Prüfpunkt 2: Setzt das eingebettete Alfima-Formular Cookies?

**Warum:**

§ 18 der Datenschutzerklärung (Fassung 11.12.2026) sagt: „Meine selbst erstellten Websites setzen keine Tracking- oder Marketing-Cookies ein.“

Die neue Core-Conflict-Seite lädt das Alfima-Leadformular „coreconflict“ als eingebetteten Rahmen (iframe) von alfima.com, und zwar direkt beim Seitenaufruf. Ob Alfima dabei Cookies setzt (z. B. `alfima_session`, `XSRF-TOKEN`, `cc_cookie_…`, `eloquent_viewable`), lässt sich nur im echten Browser prüfen. Claudes Testumgebung kann alfima.com nicht erreichen.

### Betroffene Seite

Bis zur Freigabe: https://denise-wahl.github.io/core-conflict-v2-preview.html
Nach der Freigabe ersetzt diese Seite die `index.html`: https://denise-wahl.github.io/

Nicht betroffen ist die Trainingsseite. Sie verlinkt nur auf die Alfima-Terminbuchung, und dort gilt Alfimas eigenes Cookie-Banner.

### So testest du (Chrome am Computer oder Chromebook)

1. Öffne ein neues Inkognito-Fenster, damit keine alten Cookies stören.
2. Öffne die Entwicklertools: Strg + Umschalt + I (am Mac: Cmd + Option + I).
3. Gehe zum Reiter „Application“ (deutsch: „Anwendung“) und dort links zu „Cookies“.
4. Rufe jetzt die Seite oben auf. Klicke nichts an und scrolle nur bis zum Formular.
5. Schau unter „Cookies“ nach, welche Einträge erscheinen. Notiere für jeden Eintrag Name, Domain (z. B. `alfima.com`) und Ablaufdatum („Expires“).
6. Mache einen Screenshot davon.
7. Optional: Fülle das Formular mit einer Test-E-Mail-Adresse aus, sende es ab und wiederhole Schritt 5.

Tipp: Chrome blockiert Cookies von fremden Domains in Inkognito-Fenstern oft. Wiederhole den Test deshalb einmal in einem normalen Fenster, nachdem du die Cookies für alfima.com gelöscht hast. Wenn möglich, teste auch einmal am iPhone in Safari. Dort lassen sich die Cookies aber nur mit einem Mac auslesen.

### Ergebnis eintragen

| Browser | Fenster | Vor dem Absenden: Cookies (Name, Domain, Laufzeit) | Nach dem Absenden |
|---|---|---|---|
| Chrome | Inkognito | | |
| Chrome | normal | | |

### Was danach zu entscheiden ist

- **Keine Cookies:** § 18 bleibt, wie er im Arbeitszweig formuliert ist.
- **Nur technisch notwendige Cookies** (z. B. `alfima_session`, `XSRF-TOKEN`): Die Datenschutzerklärung sollte erwähnen, dass das eingebettete Alfima-Formular diese Cookies setzt.
- **Statistik- oder Marketing-Cookies ohne Einwilligung:** Das Formular dürfte erst nach Zustimmung geladen werden (Zwei-Klick-Lösung wie beim Video), oder du klärst das mit Alfima.

## Tests vor der Veröffentlichung

Im Arbeitszweig `arbeitsstand-2026-12-14-datenschutz-funnel`, getestet von Claude mit lokalem Server (ohne Zugang zu YouTube und Alfima):

- Weiterleitungen `freebie.html` → `index.html` sowie `webinar-anmeldung (1).html`, `webinar-danke.html`, `webinarbestaetigung.html` → `webinar-anmeldung.html`: funktionieren.
- Trainingsseite: vor dem Klick keine externe Verbindung; nach dem Klick lädt youtube-nocookie.com; „Video entfernen“ funktioniert; Buchungslink zeigt auf Alfima.
- Keine Seite lädt noch Google Tag Manager, Google Fonts, ActiveCampaign, Calendly oder jsdelivr.
- Seitendesign nach Umstellung auf lokale Schriften pixelgleich (Handy 390 px und Desktop 1280 px).

Noch von Denise im echten Browser zu testen (Handy und Computer):

1. **YouTube-Video:** Auf Play tippen. Läuft das Video? Falls „Video nicht verfügbar“ erscheint: im YouTube Studio „Einbetten zulassen“ einschalten.
2. **Alfima-Formular auf der Core-Conflict-Seite:** Mit einer Test-E-Mail-Adresse anmelden. Kommt die Bestätigungs-E-Mail, und führt die Weiterleitung zur Prompt-Seite?
3. **Alfima-Terminbuchung:** Der Button auf der Trainingsseite und die Buttons auf `dankesseite.html` öffnen die richtige Buchungsseite.
4. **Prüfpunkt 2 (Alfima-Cookies)**, siehe oben.
5. **Prüfpunkt 1 (Kursvideos in Alfima)**, siehe oben.
