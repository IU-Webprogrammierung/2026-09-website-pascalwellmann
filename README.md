# Road to Hamburg

Persönlicher, nicht gewerblicher Webauftritt über meinen Trainings- und Wettkampfweg zum Hamburg-Marathon 2027. Mein Ziel ist eine neue persönliche Bestzeit und erstmals eine Marathonzeit unter vier Stunden.

## Seitenstruktur

- **Start:** Marathonziel, persönliche Kennzahlen und aktueller Stand
- **Mein Weg:** Vier Marathonstationen mit Ergebnissen und Erfahrungsberichten
- **Training:** Trainingsbereiche, Wochenstruktur, Belastungssteuerung und Trainingsphasen
- **Wettkämpfe:** Hauptwettkampf mit Streckenkarte, Vorbereitungswettkämpfe und bisherige Bilanz
- **Ausrüstung:** Persönlich genutzte Trainingsgeräte
- Ergänzend: Impressum, Datenschutzerklärung und individuelle 404-Seite

## Erweiterungen und Leistungen in der Finalisierungsphase

Das responsive Grundlayout und die zentralen Header- und Footer-Komponenten aus Phase 2 blieben erhalten. Darauf aufbauend kamen folgende Erweiterungen und Überarbeitungen hinzu:

- **Dark Mode:** Das Farbsystem wurde um ein dunkles Schema ergänzt. Ohne manuelle Auswahl gilt die Systemeinstellung. Eine manuelle Auswahl wird in `localStorage` gespeichert und bleibt beim Seitenwechsel erhalten.
- **Live-Countdown:** Auf den Hauptseiten zeigt ein Countdown Wochen, Tage, Stunden, Minuten und Sekunden bis zum Hamburg-Marathon. Er macht das Projektziel sichtbar, ohne Platz in der Navigation zu beanspruchen.
- **Marathon-Zeitleiste:** Aus den vier vorhandenen Marathonstationen entstand eine responsive Zeitleiste. Die zeitliche Abfolge ist auf einen Blick erkennbar; die Erfahrungsberichte bleiben aufklappbar.
- **Sprunglink und Zurück-nach-oben-Link:** Der Sprunglink führt nach Neuladen durch Betätigung der Tabulator-Taste + Enter direkt zum Hauptinhalt und überdeckt beim Einblenden nicht die Navigation. Auf längeren Seiten erleichtert ein beim Scrollen eingeblendeter Link die Rückkehr zum Seitenanfang.
- **Druckansichten:** Eigene Druckregeln passen Raster, Tabellen und Seitenumbrüche an. Für den Ausdruck entbehrliche Bilder werden ausgeblendet, damit die Inhalte kompakt und lesbar bleiben.
- **Individuelle 404-Seite:** Eine selbst gestaltete SVG-Strecke greift das Laufthema auf. Links zur Startseite und zu „Mein Weg“ bieten einen direkten Wiedereinstieg.
- **Refactoring:** Die Web Components melden ihre Ereignislistener beim Entfernen wieder ab. Im HTML und CSS wurden unnötige Container sowie überflüssige und widersprüchliche Regeln bereinigt, um die Pflege zu vereinfachen.
- **Verbesserungen aus manuellen Tests:** NVDA las kompakte Laufzeiten wie `04:00:51 Stunden` teilweise als Uhrzeit. Die sichtbare Schreibweise blieb erhalten; Screenreader erhalten die ausgeschriebene Dauer. Dies wurde in einem kurzen Videoausschnitt dokumentiert. Außerdem wurde der Hover-Kontrast der Aktionslinks im hellen und dunklen Modus verbessert.

## Responsive Umsetzung und CSS

- **Mobile First:** Einspaltige Grunddarstellung; Breakpoints bei `48rem` und `75rem` (bei 16 px Schriftbasis: 768 und 1200 Pixel).
- **Layout:** CSS Grid mit benannten Rasterbereichen steuert die Inhaltsanordnung. Je nach Seite entstehen zwei oder vier Spalten sowie Aufteilungen im Verhältnis von etwa zwei Dritteln zu einem Drittel. Flexbox richtet Navigation und Aktionslinks aus.
- **Wiederverwendbare Gestaltung:** Gemeinsame Button- und Kartenklassen, CSS Custom Properties für Farben und Abstände, natives CSS-Nesting, logische Eigenschaften und responsive Schriftgrößen mit `clamp()`.

## HTML

- Semantische Seitenstruktur mit `header`, `nav`, `main`, `section`, `article`, `aside` und `footer`
- Definitionslisten für Kennzahlen, `figure` und `figcaption` für Bilder und Beschreibungen sowie `time` für maschinenlesbare Datums- und Zeitangaben
- Native aufklappbare Inhalte mit `details` und `summary`
- Trainingstabelle mit `caption` sowie Spalten- und Zeilenüberschriften; auf schmalen Bildschirmen innerhalb ihres Containers horizontal scrollbar
- Individuelle Seitentitel und Meta-Beschreibungen

## JavaScript

- `<site-header>` bündelt Kopfbereich und Navigation. Das mobile Menü meldet seinen Zustand über `aria-expanded`. Beim Schließen mit `Escape` kehrt der Fokus zur Menüschaltfläche zurück. Die aktuelle Seite wird mit `aria-current="page"` gekennzeichnet.
- `<site-footer>` bindet den gemeinsamen Fußbereich ein.
- `<marathon-countdown>` bündelt die Darstellung und Aktualisierung des Countdowns, damit seine Logik nur einmal gepflegt werden muss.

## Barrierefreiheit

- Logische Überschriftenhierarchie, verständliche Link- und Buttontexte sowie sichtbare Tastaturfokus-Markierungen
- Ausreichend große Bedienelemente und kontrastreiche Farben
- Aussagekräftige Alternativtexte für inhaltliche Bilder; dekorative Bilder werden für assistive Technologien ausgeblendet
- Visuell ausgeblendete Beschriftungen, wo ein sichtbares Symbol allein nicht genügt
- Berücksichtigung der Systemeinstellung für reduzierte Bewegung über `prefers-reduced-motion`

## Bild- und Performanceoptimierung

- In der Finalisierungsphase wurden große PNG-Dateien durch passend dimensionierte WebP-Dateien ersetzt und Trainingspiktogramme verkleinert.
- Hero-Bilder, Logo und Streckenkarte bieten über `srcset` und `sizes` mehrere Auflösungen an.
- Hero-Bilder erhalten mit `fetchpriority="high"` eine höhere Ladepriorität. Weiter unten liegende Bilder werden verzögert geladen. Explizite Bildabmessungen reservieren Platz vor dem Laden.

## Tests und Qualitätssicherung

- **HTML und CSS Validator:** Alle HTML-Seiten ohne Fehler oder Warnungen validiert. Das Stylesheet wurde ohne Validierungsfehler geprüft; verbleibende CSS-Warnungen wurden gesichtet.
- **Lighthouse:** Alle Seiten in Microsoft Edge mobil und am Desktop geprüft. Die Bewertungen für Performance, Barrierefreiheit, Best Practices und SEO lagen nahezu durchgehend im oberen grünen Bereich.
- **Tastatur und NVDA:** Tastaturbedienung manuell geprüft. Mit NVDA wurden unter anderem der Sprunglink, die Überschriftennavigation und die Ausgabe der Laufzeiten getestet. Eine kurze Aufnahme veranschaulicht die Sprachausgabe bei Maus- und Tastaturnavigation.
- **Darstellung und Funktion:** Alle Seiten bei Breiten von 360 bis 1920 Pixeln und bei 200 Prozent Zoom geprüft. Links, Bilder, aufklappbare Elemente, Netzwerkanfragen, Browserkonsole und Druckansichten kontrolliert. Zusätzliche Darstellungs- und Funktionstests in Firefox durchgeführt.

## Entwicklung

- Die Website wurde mit HTML, CSS und Vanilla JavaScript umgesetzt, ohne externe Frameworks oder Schriftarten.
- Bilder wurden mit Squoosh komprimiert und skaliert.
- Die Entwicklung wurde mit Git und GitHub versioniert. Erweiterungen, Refactorings und Fehlerkorrekturen sind in getrennten Commits dokumentiert.
