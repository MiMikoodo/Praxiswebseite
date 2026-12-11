# PROJEKT-NOTIZ (für zukünftige Bearbeitungssitzungen)

Diese Datei ist das „Gedächtnis" des Projekts. **Bitte zuerst lesen, bevor Änderungen
an der Website gemacht werden.** Die Nutzerin hat keine Programmierkenntnisse – alle
Erklärungen auf Deutsch, Schritt für Schritt, laienverständlich.

---

## Projekt

- Website der **Psychotherapeutischen Privatpraxis Woweruhn** (Yvonne Woweruhn,
  Psych. M.Sc., tiefenpsychologisch fundiert, Erlangen), Schwerpunkt Gruppentherapie.
- Liegt auf **GitHub Pages**: https://mimikoodo.github.io/Praxiswebseite/
- **Repository:** `MiMikoodo/Praxiswebseite` (public), Branch `main`,
  **SHA-256-Repository** (wichtig bei Commits, siehe unten).
- Betreiberin des GitHub-Kontos: **MiMikoodo** (E-Mail: yvowo@yahoo.de).
- **Eigene Domain seit letzter Sitzung:** `tiefenpsychologie-erlangen.de` (bei IONOS
  registriert), Praxis-E-Mail: **mail@tiefenpsychologie-erlangen.de** (IONOS-Postfach).
  Formular-Empfang noch überprüfen (Formspree-Konto). Umstellung Website-E-Mail ist
  erledigt; DNS/Custom-Domain-Setup: Nutzerin trägt bei IONOS die GitHub-Pages-A-Records
  (185.199.108-111.153) und CNAME www → mimikoodo.github.io ein, dann in GitHub
  Settings → Pages → Custom domain `tiefenpsychologie-erlangen.de` hinterlegen
  (GitHub erstellt die CNAME-Datei selbst), danach Enforce HTTPS.
- **OFFIZIELLER START am 11.12.2026 (Nutzerin: „jetzt starten"):** noindex wurde von
  8 Seiten entfernt (index, therapie, diagnostik, supervision, balintgruppen,
  kostenerstattung, impressum, datenschutz). **im-aufbau.html BEHALT noindex**
  (Platzhalter soll nicht in Google landen; Nav-Links Diagnostik/Supervision/
  Balintgruppen + Kachel "Berufliche Zusammenarbeit" zeigen noch dorthin – wenn
  diese Seiten fertig sind: freischalten wie bei therapie.html und dann prüfen,
  ob im-aufbau.html noch gebraucht wird).

## Technik-Regeln (in dieser Umgebung erarbeitet – beachten!)

- Arbeiten: Repo nach `/tmp/push` klonen, dort ändern, committen, pushen.
- **Commit IMMER mit `--no-gpg-sign`**, sonst schlägt der Push fehl (Signatur → HTTP 403).
- Nicht möglich/blockiert: `git remote add`, `gh api`-Mutationen (POST/PUT/PATCH), `curl`.
- **Ordner `bilder/` NIEMALS löschen, leeren oder umbenennen** – enthält die Fotos der
  Nutzerin (hero.jpg = Bäume fürs Hero, portrait.jpg = Portrait, hintergrund.jpg = ihr
  Marmor-Bild mit Web-Kopie hintergrund-web.jpg, gruppe.png = Original Gruppenbild mit
  bearbeiteter Web-Kopie gruppe-web.jpg). Neue Bilddateien ergänzen ist erlaubt.
- Die Nutzerin lädt Dateien über die GitHub-Weboberfläche hoch
  (Add file → Upload files → **Commit changes** – letzteres nicht vergessen).
- Nach jeder CSS-Änderung: **Cache-Buster erhöhen** (`css/stil.css?v=N` in allen
  HTML-Dateien um 1 hochzählen), sonst sieht die Nutzerin alte Designs.
- Nutzerin kann nur via Weboberfläche: bearbeiten lassen = Dateien hier ändern + pushen.
- **Branch-Workflow (seit Domain-Start vereinbart):** Größere Umbauten laufen auf
  einem eigenen Branch (Arbeitskopie), NICHT direkt auf main – die live Website
  bleibt unberührt, bis die Änderungen über Pull Request/merge auf main kommen.
  Kleinigkeiten (Tippfehler etc.) dürfen weiter direkt auf main.
  **THERAPIE-UMBau ABGESCHLOSSEN (gemerged & live, Commit 13a3560):** therapie.html
  mit Nutzerin-Text-Feinschliff + neuem Gruppenraum-Foto (gruppenraum-web.jpg,
  Original gruppenraum.png bleibt im Ordner), im-aufbau.html-Formulierung
  ("möchten sich anmelden"). Branch `vibe/therapie-5076a4` lokal gelöscht; auf
  GitHub konnte die Umgebung das Löschen nicht (Löschen von Branches darf nur die
  Nutzerin selbst über die Weboberfläche – bitte erledigen, auch die 3 alten
  `vibe/hero-bank-*`-Branches vom 9.12., deren Inhalt längst von main überholt ist).

## Gestaltung (fest vereinbart)

- Farbwelt: **Malve = mitteldunkles Lila** (#71566e / dunkel #59465a, hell #eadfe9),
  Altrosa-Töne (#eae0dc, #ece3e0, Kacheln #faf6f4), Titel #4e3f4d.
  WICHTIG: Die Nutzerin versteht unter „Mauve" LILA, **nicht braun** – nicht erneut
  Richtung Braun abweichen.
- Hero oben = Bäume (hero.jpg), leicht abgedunkelt (0.28/0.46), helle Schrift.
- Marmor (hintergrund-web.jpg) = Hintergrund der „Zwei Wege"-Kacheln mit hellem
  Schleier (0.72), DAZU (Nutzerin-Wunsch): hinter dem Kontaktbereich auf der
  Startseite (index.html #kontakt) und im Inhaltsbereich der Umbau-Seite
  (im-aufbau.html). Immer über dieselbe Klasse `.bereich-marmor` mit hellem
  Schleier. **Nicht** als Hero verwenden (wurde schon einmal versehentlich
  vertauscht und zurückgesetzt).
- Struktur: index.html (nur zwei schlanke Weg-Kacheln ohne Unterteilungen: „Für
  Patientinnen und Patienten" → therapie.html; „Berufliche Zusammenarbeit" →
  supervision.html), dazu Unterseiten therapie/diagnostik/supervision/balintgruppen/
  kostenerstattung + impressum/datenschutz. FAQ steht auf therapie.html.
- Datenschutz-Erklärung öffnet als **Popup-Modal** auf jeder Seite (Link mit
  `data-ds-modal`); datenschutz.html zusätzlich mit „× Fenster schließen"-Knopf.
- Kontaktformular: **Formspree, Code `xbgoveva`, getestet und funktionsfähig.**
- Gruppenbild auf therapie.html: gruppe-web.jpg (zugeschnitten, Wände warmes Greige,
  Boden warmes Holz, entsättigt). Objekte hinzufügen/wegretuschieren ist mit den
  vorhandenen Mitteln NICHT möglich – nur Zuschnitt/Farbe/Helligkeit.
- IONOS-DNS-Anleitung wurde der Nutzerin geschickt (A-Records 185.199.108-111.153
  für tiefenpsychologie-erlangen.de, CNAME www → mimikoodo.github.io, dann GitHub
  Settings → Pages → Custom domain, Enforce HTTPS).

## Offene Punkte (Stand: letzte Sitzung)

1. **Impressum: FERTIG (diese Sitzung erledigt):** Alle 3 Platzhalter ersetzt.
   Kammer = Psychotherapeutenkammer Bayern (PTK Bayern), Birketweg 30, 80639
   München, Körperschaft des öffentlichen Rechts (Tel. 089 51 55 55-0,
   info@ptk-bayern.de). Berufsbezeichnung „Psychologische Psychotherapeutin“,
   Approbation verliehen in der Bundesrepublik Deutschland. Berufsordnung-Link
   (PDF der PTK Bayern) + Berufsrecht-Seite verlinkt. Als Berufsaufsicht ist die
   PTK Bayern selbst eingetragen (gesetzliche Berufsaufsicht nach HKaG, lt.
   Kammer-Seite „Beschwerden und Berufsaufsicht“). → Nutzerin soll das
   noch kurz bei der Kammer bestätigen lassen (E-Mail genügt).
2. **Barrierefreiheit:** ERLEDIGT am 11.12.2026 – Nutzerin hat finalen Wortlaut
   gegeben; im Aufklapper "Anfahrt & Parken" (index.html) steht jetzt:
   "Bitte beachten Sie: Der Zugang zur Praxis ist nicht vollständig barrierefrei
   (Erdgeschoss, Absatzstufe, schmale Eingangstür)!" (Klasse kontakt-zusatz,
   das gelbe Platzhalter-Warnfeld ist entfernt).
3. **Beim Start:** ERLEDIGT am 11.12.2026 (siehe "OFFIZIELLER START" oben):
   noindex von 8 Seiten entfernt, im-aufbau.html behält es.
   Search Console + Bing sind eingerichtet, Sitemap eingereicht.
   Nach dem Start: Nutzerin setzt in der Search Console "Indexierung beantragen"
   für die wichtigen Seiten (index, therapie) – Anleitung wurde gegeben.
   Später prüfen: Sitemap-Status auf "Erfolgreich", Bing-Sitemap, Enforce HTTPS.
4. Praxisbilder (Raum/Praxis) will die Nutzerin später evtl. ergänzen.
5. **Kontaktformular vollständig entfernt** (Startseite UND Datenschutzerklärung,
   Formspree-Absatz gelöscht, Nummerierung angepasst): Kontakt läuft nur noch über
   Telefon/E-Mail-Karten. CSS für Formulare bleibt ungenutzt in stil.css, falls es
   später zurückkommt.
6. **"Im Aufbau"-Zustand:** Die fertigen Unterseiten (therapie.html,
   diagnostik.html, supervision.html, balintgruppen.html, kostenerstattung.html)
   bleiben im Repo UND online erreichbar (direkte URL), nur verlinkt sind sie nicht.
   TEILWEISE FREIGESCHALTET (Nutzerin-Wunsch, Stand letzte Sitzung): die
   **Therapie-Seite ist verlinkt** – index.html Nav-Link "Therapie" UND die
   Weg-Kachel "Patientinnen und Patienten" zeigen auf therapie.html. Alle anderen
   Links (Diagnostik/Supervision/Balintgruppen, Kachel "Berufliche Zusammenarbeit")
   zeigen weiterhin auf im-aufbau.html. Zum Freischalten später: Links in
   index.html auf die jeweiligen Unterseiten setzen.
   AUCH DEAKTIVIERT (auf Wunsch, Seite wird überarbeitet):
   a) index.html Hinweiszeile: KEV-Link KOMPLETT AUSBLENDET (steht als
      HTML-Kommentar mit Anleitung in der Datei; Freischalten = Kommentar
      entfernen, Link zeigt dann direkt auf kostenerstattung.html).
   b) therapie.html FAQ: Link zeigt noch auf im-aufbau.html (1 Stelle).
7. **Startseite aktuell:** Hero nur noch "Kontakt aufnehmen"-Button ("Mein Angebot"
   entfernt), Hero-Textblock leicht nach oben verschoben (top: -1.6rem),
   Patienten-Kachel (Titel jetzt "Patientinnen und Patienten", ohne "Für") mit Wimpel-Grafik.
8. **Datenschutz-Modal:** nur noch EIN Schließen-Knopf (unten, knopf-haupt);
   oberer "× Fenster schließen"-Knopf auf allen Seiten entfernt (Escape und
   Klick-daneben funktionieren weiterhin).
9. **Datenschutz-SEITE (datenschutz.html):** "× Fenster schließen"-Button
   (window.close) entfernt; stattdessen "← Zurück zur Startseite" OBEN und UNTEN.
   Im Modal werden ALLE Zurück-Links automatisch ausgeblendet (Fehler behoben:
   es wurde nur der erste entfernt, der untere blieb sichtbar – im Modal
   erschienen dadurch "Fenster schließen" UND "← Zurück zur Startseite";
   jetzt entfernt der Injektions-Code alle .zurueck-Elemente).
10. **Wimpelband FINAL (Stand letzte Sitzung): AKTUELLER STAND ÜBERSTEIGT
    DIESE BESCHREIBUNG:** Auf Nutzerin-Wunsch zeigt jetzt AUCH DER DESKTOP
    dasselbe gerades Text-Band wie mobil (Klasse `.weg-flagge-text`, Rosa
    #ef9db2, Schrift MALVE var(--akzent), gerade Enden, rotate -3.5deg).
    DESKTOP-FEINJUSTIERUNG (auf Nutzerin-Wunsch): etwas breiter (width 108%,
    Enden laufen hinter die Kachelkante), größere Schrift (0.95rem statt
    0.8rem), mehr Polster (0.55rem 1rem), Position mittig zwischen
    Kachel-Oberkante und Überschrift (top 16% der Kachelhöhe). Damit keine
    Ecke über die Kachel hinausragt: `.weg` hat jetzt
    overflow:hidden (Desktop); MOBIL unverändert (Media Query pinnt top
    0.6rem / width 100% / 0.8rem / 0.4rem 0.6rem, .weg dort overflow:visible).
    Die Wimpel-Grafik wird nirgends
    mehr verwendet: `<img class="weg-flagge-grafik">` aus index.html
    entfernt; wimpel-kurz.png / wimpel-3d.png / wimpel.png bleiben UNANGETASTET
    im Ordner bilder/ liegen. Geschichte der Entwicklung: Nutzerin wollte Spitzen weg
    (wirkten kitschig, aber NICHT halbrund) + diagonale Lage über die linke
    obere Kachel-Ecke. Umsetzung: aus ihrer Grafik wimpel.png wurde per PIL ein
    Bilder im Repo: **wimpel-gerade.png** (661x224, nur Mittelteil, VERWORFEN
    – Fehlversuch ohne 3D-Optik) und **wimpel-3d.png** (1048x301, AKTIV:
    Zackenspitzen entfernt, Faltung/3D-Optik bleibt, gerade Enden).
    Desktop: WAAGRECHT mittig, IN der Kachel oberhalb der Ueberschrift
    (top 10% / left 50% / translateX(-50%) / width 66% = gleiche Bandhoehe wie ehemals 80% bei der langen Grafik). Grafik jetzt
    **wimpel-kurz.png** (868x301 – Enden nochmal 90px je Seite gekuerzt,
    3D-Falten bleiben; wimpel-3d.png = laengere Vorstufe). Entwicklung:
    schraeg (-45/-35deg) verworfen -> waagrecht auf Kachelkante (top -8%)
    -> auf Wunsch "ein Stueck weiter runter, ueber der Schrift".
    (Vorangegangene schraege Varianten wurden von der Nutzerin verworfen.)
    MOBIL: Grafik ausgeblendet, stattdessen CSS-Text-Band .weg-flagge-text
    (Rosa #ef9db2, Schrift Hellblau #e9f5fb, GERADE Enden, kein Halbrund),
    liegt unterhalb der Kacheloberkante im Kachelinneren (top 0.6rem,
    width 100% = exakt
    kachelbreit, KEIN seitlicher Überstand, KEIN white-space:nowrap –
    Ursache des linken Abschneidens war vermutlich Schrift-Zoom des Handys:
    nowrap-Text wuchs ueber den Bildrand; jetzt darf der Text umbrechen),
    rotate -3.5deg = links unten/rechts oben, .weg mobil overflow: visible.
    Mobile Schriftfarbe: MALVE var(--akzent) auf Rosa-Band (Nutzerin-Wunsch;
    vorher Hellblau #e9f5fb). Nutzerin hat den neuen Zustand noch NICHT
    gesehen – Feinjustierung (Position/Größe) wahrscheinlich nötig.
    3D-S-Kurve und zackige/halbrunde Enden sind verworfen.
11. **Cache-Buster aktuell: v30** in allen 9 HTML-Seiten.
12. **TODO-CHECKLISTE.md** wurde auf den neuen Stand umgeschrieben (Formular raus,
    Domain-Block ergänzt, Unterseiten nur direkt per URL testbar).
6. **Domain-Setup:** IONOS-DNS (A-Records 185.199.108-111.153, CNAME www →
   mimikoodo.github.io) + GitHub Pages Custom domain + Enforce HTTPS – Anleitung
   an Nutzerin noch ausstehend.
7. **Erreichbarkeitshinweis** (Telefon nicht durchgehend): Aufklapper in der
   Anrufen-Karte wurde entfernt; Nutzerin hat stattdessen die Kontakt-Einleitung
   „Da ich die meiste Zeit in Gesprächen bin, erreichen Sie mich am besten per
   E-Mail.“ selbst im Web-Editor ergänzt – damit abgedeckt.
8. Gemeinsame Aufgabenliste: **TODO-CHECKLISTE.md** (im Repo) – dort aktuellen Stand pflegen.

## Erledigt in letzter Sitzung (Commit 3fea8b6)

- Datenschutz-Modal: „Fenster schließen“-Knopf jetzt OBEN und UNTEN (alle 8 Seiten,
  JS verdrahtet alle .modal-zu-Buttons via querySelectorAll).
- Besuchte Links: Buttons bleiben lesbar (a.knopf-haupt:visited = weiß,
  knopf-zweit:visited = Akzent, nav-aktion:visited = weiß; a.weg:visited = Titelfarbe).
- Startseite: Zwei Weg-Kacheln ohne Beschreibungstexte, nur Überschrift,
  ganze Kachel als Link (therapie.html / supervision.html).
- Kontakt-Karten Anrufen/Schreiben ohne „Mehr erfahren“-Aufklapper.
- Cache-Buster auf v6. index.html: Parallel-Änderungen der Nutzerin (Vita-Texte,
  Kontakt-Einleitung, Supervisorin-Formulierung) übernommen/merged.

## Umgang mit der Nutzerin

- Sie ist Psychotherapeutin ohne Technik-Erfahrung: Jargon vermeiden, alles als
  nummerierte Schritte erklären, Fachbegriffe kurz übersetzen.
- Designs gern mit Begründung vorstellen und Alternativen anbieten; sie entscheidet.
- Sie testet selbst (Formulare, Handy-Ansicht) und gibt Rückmeldung in Stichpunkten.
