# Ihre Praxis-Website – Die Komplett-Anleitung

Diese Anleitung ist für Menschen ohne Programmier-Erfahrung geschrieben.
Gehen Sie sie einfach Schritt für Schritt durch. Sie können nichts "kaputt
machen" – jede Änderung ist rückgängig machbar.

---

## Teil 1: Was Sie gerade haben

Ihr Website-Paket besteht aus einem Ordner (`praxis-website`) mit folgenden
Dateien:

| Datei | Was es ist |
|---|---|
| `index.html` | Die **Startseite** (Übersicht mit zwei Wegen, Über mich, Kontakt) |
| `therapie.html` | Unterseite: Psychotherapie + häufige Fragen |
| `diagnostik.html` | Unterseite: AD(H)S-Diagnostik |
| `supervision.html` | Unterseite: Supervision, Lehrtherapie, Dozentin |
| `balintgruppen.html` | Unterseite: Balintgruppen (geplant ab Herbst/Winter 2027) |
| `kostenerstattung.html` | Unterseite: Kostenerstattungsverfahren |
| `impressum.html` | Impressum (in Deutschland gesetzlich Pflicht) |
| `datenschutz.html` | Datenschutzerklärung |
| `css/stil.css` | Das **Design** (Farben, Schriften, Layout) |
| `bilder/` | Hier kommen **Ihre Bilder** hinein (siehe README.txt im Ordner) |
| `ANLEITUNG.md` | Diese Anleitung |

**Wichtig:** Alle Stellen, die Sie ausfüllen müssen, stehen in
**eckigen Klammern** wie `[Ihr Name]`. Suchen Sie einfach nach `[` – dann
finden Sie jede einzelne Stelle.

---

## Teil 2: Die Seite am eigenen Computer ansehen (ohne Internet)

1. Öffnen Sie den Ordner `praxis-website` auf Ihrem Computer.
2. Machen Sie einen **Doppelklick auf `index.html`**.
3. Die Website öffnet sich in Ihrem Browser (Chrome, Firefox, Safari ...).

Das ist alles. So können Sie jederzeit in Ruhe prüfen, wie alles aussieht.

---

## Teil 3: Ihre Texte einsetzen

Öffnen Sie `index.html` mit einem Text-Editor (Windows: "Editor"/Notepad,
Mac: "TextEdit" – dort in den Einstellungen "Reiner Text" wählen;
empfohlen und kostenlos: das Programm **VS Code** von code.visualstudio.com).

Ersetzen Sie alle Stellen in eckigen Klammern, zum Beispiel:

- `[Ihr Name]` → Ihr Name
- `[Ihr Ort]` → Ihre Stadt
- `[XXXX XXXXXXX]` → Ihre Telefonnummer (sieht in `index.html` in der Zeile
  mit `tel:` aus wie `tel:+49XXXX XXXXXXX` – dort auch die Nummer im
  internationalen Format einsetzen, z. B. `tel:+491721234567`)
- `[Straße Hausnummer]`, `[PLZ Ort]` → Ihre Praxisadresse
- `praxis@ihre-domain.de` → Ihre E-Mail-Adresse (kommt mehrfach vor)
- Die Beschreibungen bei Gruppentherapie/Einzeltherapie in den eckigen
  Klammern → Ihre eigenen Texte

**Sprechzeiten, Kosten, FAQ:** Passen Sie die Antworten unter "Häufige
Fragen" an Ihre Praxis an – oder löschen Sie einen ganzen Fragen-Block,
indem Sie von `<details>` bis zum schließenden `</details>` alles entfernen.

**Kontakt-Formular:** Damit Nachrichten wirklich bei Ihnen ankommen, müssen
Sie einmal (kostenlos) ein Formular-Konto anlegen:

1. Gehen Sie auf **https://formspree.io** und erstellen Sie ein Konto
   (kostenloser Plan reicht für den Anfang völlig aus).
2. Legen Sie dort ein neues Formular an und geben Sie Ihre E-Mail-Adresse an.
3. Formspree zeigt Ihnen eine Adresse wie `https://formspree.io/f/abc12345`.
4. Öffnen Sie `index.html`, suchen Sie nach `formspree.io/f/XXXXXXXX`
   und ersetzen Sie `XXXXXXXX` durch Ihre Zeichenfolge von Formspree.

Danach landet jede Nachricht aus dem Formular automatisch in Ihrem
E-Mail-Postfach.

---

## Teil 4: Ihre Bilder einfügen

1. Benennen Sie Ihre beiden Bilder um in genau: `hero.jpg` (großes Bild
   oben) und `portrait.jpg` (Bild von Ihnen).
2. Verschieben/kopieren Sie beide in den Ordner `praxis-website/bilder/`.
3. Fertig – die Website zeigt sie automatisch an.

Wenn Ihre Bilder anders heißen (z. B. `IMG_1234.jpg`): entweder die Datei
umbenennen oder in `index.html` den Bildpfad anpassen
(`src="bilder/IMG_1234.jpg"`).

**Noch keine passenden Bilder?** Die Seite funktioniert auch ohne –
alternativ können Sie kostenlose, lizenzfreie Fotos nutzen, z. B. von
https://unsplash.com oder https://www.pexels.com (Suchbegriffe: "therapy
room", "plants interior", "calm office").

---

## Teil 5: Die Website ins Internet bringen (kostenlos, Schritt für Schritt)

Am einfachsten und dauerhaft kostenlos geht es mit **GitHub Pages**.
Sie brauchen dafür einmalig ca. 20–30 Minuten und eine E-Mail-Adresse.

### Schritt 1: Konto anlegen
1. Gehen Sie auf **https://github.com** → "Sign up" → Konto erstellen.
2. Bestätigen Sie Ihre E-Mail-Adresse.

### Schritt 2: Ordner hochladen
1. Nach dem Anmelden klicken Sie oben rechts auf das **"+"** →
   **"New repository"**.
2. Name: z. B. `praxis-website`. Haken bei **"Public"**. Klick auf
   **"Create repository"**.
3. Auf der nächsten Seite klicken Sie auf den Link **"uploading an existing
   file"**.
4. Ziehen Sie den **kompletten Inhalt** Ihres Ordners `praxis-website`
   (alle Dateien inkl. Ordner `css` und `bilder`) mit der Maus in das
   Browser-Fenster.
5. Klicken Sie unten auf **"Commit changes"**.

### Schritt 3: Website aktivieren
1. In Ihrem neuen Repository oben auf **"Settings"** klicken.
2. Links im Menü auf **"Pages"** klicken.
3. Bei "Source" **"Deploy from a branch"** wählen, darunter Zweig
   **"main"** und Ordner **"/ (root)"** → **"Save"**.
4. Nach 1–2 Minuten erscheint dort eine Adresse wie:
   `https://ihr-benutzername.github.io/praxis-website/`
   **Das ist Ihre fertige Website im Internet!**

### Schritt 4: Eigene Webadresse (optional, ca. 10–15 €/Jahr)
Wenn Sie möchten, dass die Adresse z. B. `praxis-ihrename.de` lautet:
1. Kaufen Sie eine Domain bei einem Anbieter wie **IONOS**, **Strato** oder
   **checkdomain**.
2. GitHub Pages → Settings → Pages → bei "Custom domain" Ihre Domain
   eintragen.
3. Beim Domain-Anbieter die DNS-Einstellungen setzen (der jeweilige
   Support erklärt das freundlich – sagen Sie einfach: "GitHub Pages
   einrichten"). GitHub zeigt Ihnen die benötigten Werte unter Settings →
   Pages an.

### Später etwas ändern?
Öffnen Sie github.com → Ihr Repository → die Datei anklicken (z. B.
`index.html`) → Stift-Symbol → Text ändern → "Commit changes".
Die Änderung ist nach ca. 1 Minute online. Kein Download, kein Fachwissen.

---

## Teil 6: Rechtliches – bitte nicht überspringen

Als Heilberufler/Heilberuflerin in Deutschland gelten einige Pflichten:

1. **Impressum** (`impressum.html`): Alle Stellen in eckigen Klammern
   ausfüllen. Ihre Kammer hilft Ihnen gern bei den genauen Angaben
   (Aufsichtsbehörde, Berufsordnung).
2. **Datenschutzerklärung** (`datenschutz.html`): Das Grundgerüst ist
   vorbereitet, aber lassen Sie sie von einem Datenschutzbeauftragten oder
   einer fachkundigen Person prüfen – gerade bei Gesundheitsdaten.
3. **Heilmittelwerbegesetz (HWG) & Berufsrecht:** Aussagen wie "Ich heile
   ..." oder Erfolgsgarantien sind nicht zulässig. Die Formulierungen auf
   der Seite sind bewusst neutral gehalten – wenn Sie eigene Texte
   ergänzen, bleiben Sie bei der Beschreibung Ihrer Angebote.
4. **Keine Patientenbewertungen** ohne ausdrückliche schriftliche
   Einwilligung der Betroffenen.

---

## Teil 7: Farben und Design ändern (optional)

Das gesamte Design steckt in **einer einzigen Datei**: `css/stil.css`.
Ganz oben unter `FARBEN` stehen die Farben. Beispiel: Möchten Sie statt
Grün ein warmes Blau? Ändern Sie die Zeile

    --akzent: #4a6b5d;

in z. B.

    --akzent: #4a6b7d;

und speichern. Das war's – die ganze Website wechselt die Farbe.
Farbcodes zum Ausprobieren: https://www.color-hex.com

---

## Während der Bauphase: Website bleibt unsichtbar für Google

Solange die Website „under construction" ist, enthält **jede Seite** die Zeile
`<meta name="robots" content="noindex, nofollow">`. Das bedeutet: Google nimmt die
Seiten nicht in die Suche auf, auch wenn es sie findet. Sie selbst und Leute, denen
Sie den Link schicken, können alles normal ansehen.

**Beim offiziellen Start:** Sagen Sie mir Bescheid – ich entferne diese Zeile auf
allen Seiten, und danach kann die Website bei Google gefunden werden.

## Checkliste vor dem Online-Gang

- [ ] Alle `[eckigen Klammern]` in `index.html` ersetzt
- [ ] Telefonnummer UND der `tel:`-Link aktualisiert
- [ ] E-Mail-Adresse überall ersetzt
- [ ] Formspree-Konto eingerichtet und Code im Formular eingetragen
- [ ] Bilder `hero.jpg` und `portrait.jpg` im Ordner `bilder/`
- [ ] Impressum ausgefüllt
- [ ] Datenschutzerklärung fachlich prüfen lassen
- [ ] Website einmal am Handy angesehen (sieht automatisch gut aus)
- [ ] Mir Bescheid geben: `noindex`-Zeile entfernen, damit Google die Seite findet

Viel Erfolg mit Ihrer Praxis-Website!
