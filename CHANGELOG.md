# Changelog

Alle wesentlichen Aenderungen an der DBW Immo Suite werden hier dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/de/1.1.0/)
und dieses Projekt verwendet [Semantic Versioning](https://semver.org/lang/de/).

---

## [2.15.1] - 2026-12-14

### Behoben

- **Objektliste liess sich seitlich scrollen, am Handy fehlte dadurch das Menue** - Die unsichtbaren Auswahlfelder hinter den Zimmer-Pillen im Filter ("Alle", "1+" bis "5+") waren absolut positioniert, die Pille selbst aber nicht. Sie hingen deshalb am aeusseren Filter-Container, uebernahmen dessen volle Breite und ragten aus dem eingeklappten Filterbereich heraus. Folge: die Seite war deutlich breiter als der Bildschirm (gemessen 592 statt 375 px am Handy, 2312 statt 1440 px am Desktop), mit waagrechtem Scrollbalken, und bei Themes mit Menue-Button rechts oben lag dieser ausserhalb des Bildes. Die Pille ist jetzt der Bezugsrahmen fuer ihr Auswahlfeld, das Feld selbst ist auf 1 px begrenzt. Aussehen, Klick, Tastaturbedienung und Filterergebnis sind unveraendert (geprueft auf zwei Kundenseiten bei 375, 820 und 1440 px).

---

## [2.15.0] - 2026-10-07

### Hinzugefuegt

- **Immo Grid: Seitennavigation abschaltbar** - Neuer Schalter "Seitennavigation anzeigen" unter Darstellung. Aus = reiner Teaser (z.B. drei neueste Objekte auf der Startseite mit eigenem Button zur Uebersicht): keine Seitenzahlen, und das Grid zeigt auch unter /page/2/ immer die neuesten Objekte. Standard bleibt "an", damit bestehende Seiten, die das Grid als komplette Liste nutzen, nichts verlieren.

### Behoben

- **Seitennavigation auf der statischen Startseite blaetterte nicht** - WordPress legt /page/2/ auf einer statischen Startseite nicht in `paged`, sondern in `page` ab. Grid, Referenzen und die Shortcodes lasen nur `paged` und zeigten deshalb auf jeder Seite wieder Seite 1 (aufgefallen auf betz-immobilien.com). Die Seitenzahl kommt jetzt aus einem gemeinsamen Helfer, der beide Faelle kennt.

---

## [2.14.4] - 2026-09-09

### Behoben

- **Import brach an einem Hoster-Ordner ab, nicht an den Daten** - Die Suche nach losen XML-Dateien lief rekursiv durch das gesamte Import-Verzeichnis. Auf CloudLinux-Servern (WP-Space) liegt dort ein `.cagefs`-Skelett, dessen Symlinks aus dem erlaubten Bereich herauszeigen. Ein einziges `isFile()` darauf loeste eine open_basedir-Meldung aus, die den kompletten Lauf abbrach: jeder Import ohne neue ZIPs wurde als "Fehler" protokolliert, und bei Laeufen mit ZIPs kam der Abbruch nach der Verarbeitung - wodurch die Garbage Collection nie erreicht wurde und verkaufte Objekte bei einem Vollabgleich stehen blieben. Der Scan ueberspringt jetzt Verzeichnisse mit fuehrendem Punkt und laeuft bei einem unlesbaren Unterordner weiter, statt aufzugeben. Betrifft Import, Analyse und Testlauf.

---

## [2.14.3] - 2026-09-07

### Geaendert

- **Textangaben in der Kostenliste stehen unter ihrem Label** - Betraege gehoeren rechtsbuendig in eine Spalte, damit die Zahlen untereinander fluchten. Ganze Saetze nicht: Eine Provisionsklausel wie "3,57% inkl. gesetzl. MwSt. auf den notariell beurkundeten Kaufpreis" lief rechtsbuendig ueber drei Zeilen, und bei Flattersatz nach links findet das Auge den Zeilenanfang nicht. Werte, die kein Betrag sind, stehen jetzt linksbuendig unter ihrem Label. Betrifft die Kaeuferprovision und "In den Nebenkosten enthalten"; kurze Werte wie "3 MM" oder "481 €" bleiben zweispaltig.

---

## [2.14.2] - 2026-09-07

### Geaendert

- **Kaeuferprovision ist eine Zeile, kein Satz** - Sie stand als "zzgl. ..." unter dem Preis und musste sich sprachlich in den Satz fuegen. Das ging nur bei kurzen Werten gut. Jetzt steht sie als Label/Wert-Zeile bei den uebrigen Kosten, wie es ImmobilienScout24 in seinem Kosten-Block auch macht. Lange Angaben ("3,57% inkl. gesetzl. MwSt. auf den notariell beurkundeten Kaufpreis") brechen dabei in der Wertspalte um, statt die Zeile auseinanderzuziehen. Bei Kaufobjekten steht der Preis damit allein, ohne Beisatz.

---

## [2.14.1] - 2026-09-07

### Behoben

- **Provisionszeile stand falsch herum** - Die neue Preiszeile schrieb "zzgl. 3,57% inkl. gesetzl. MwSt. auf den notariell beurkundeten Kaufpreis Kaeuferprovision". Makler tragen in `aussen_courtage` haeufig einen ganzen Satz ein, und ein nachgestelltes Label kippt den dann. Jetzt steht das Label vorne: "zzgl. Kaeuferprovision 3,57% inkl. gesetzl. MwSt. auf den notariell beurkundeten Kaufpreis".

---

## [2.14.0] - 2026-09-07

### Geaendert

- **Highlights-Box neu aufgebaut** - Durch die Ergaenzungen aus 2.12.0 (Stellplatzmiete, Heizkosten, Kaution) war die Box auf zehn gleich laute Zeilen gewachsen. "Anzahl Badezimmer: 1" stand in derselben Groesse da wie die Kaltmiete, und der Preis, wegen dem die Box ueberhaupt existiert, war Zeile sechs von zehn.
  - **Der Preis fuehrt.** Gross, oben, allein, darunter klein die Nebenrechnung ("zzgl. 300 € Nebenkosten · Warmmiete 1.990 €"). Bei Kaufobjekten steht die Kaeuferprovision in dieser Zeile statt als eigener Block.
  - **Die Fakten stehen zweispaltig** (Flaeche, Zimmer, Schlafzimmer, Bad, Etage, Grundstueck, Energieklasse) statt als sieben volle Zeilen. Gleiche Information, etwa halbe Hoehe.
  - **Nebenkosten-Angaben** (Hausgeld, Stellplatz, Heizkosten, Kaution) stehen abgesetzt als Kleingedrucktes. Detailangaben duerfen wie Detailangaben aussehen.
  - Bewusst **kein Aufklapper**: In einer klebrigen Seitenleiste springt das Layout beim Aufklappen, und niemand sollte klicken muessen, um die Warmmiete zu sehen.
  - Die Ueberschrift "Highlights" ist nur noch fuer Screenreader da. Das Preis-Label ist die eigentliche Ueberschrift der Box.
  - Die Trennlinien der Box kamen aus `rgba(255,255,255,...)` und setzten damit voraus, dass die Box dunkel eingefaerbt ist. Bei einer hellen Highlights-Farbe aus dem Customizer waren sie unsichtbar. Sie nutzen jetzt dieselben abgeleiteten Tokens wie der Rest.

### Entfernt

- Die Modifier `dbw-highlights-provision`, `dbw-highlights-request` und `dbw-highlights-energy` als Listenzeilen. Die Box rendert keine flache Liste mehr.

---

## [2.13.0] - 2026-09-07

### Geaendert

- **Flaechen werden abgeleitet statt gemalt** - Die Eckdaten-Kacheln, der Objektdaten-Block, das Energie-Panel, die Ausstattungs-Badges und die Ansprechpartner-Karte hatten feste helle Fuellungen (`#f8f9fa`, `#f5f5f5`, `#fff`). Das war keine Farbwahl, sondern die stille Behauptung "die Seite hinter mir ist weiss". Auf einer Website mit farbigem Hintergrund lagen die Kacheln als graue Flecken darauf.
  - Neue Tokens `--dbw-surface`, `--dbw-surface-strong`, `--dbw-hairline`, `--dbw-hairline-soft`, `--dbw-label`, `--dbw-radius-lg`. Sie mischen die Flaeche aus der geerbten Textfarbe (`color-mix` mit `currentColor`). Das Plugin kennt den Seitenhintergrund des Themes nicht, erbt aber dessen Textfarbe - eine daraus gemischte Flaeche passt auf jeden Grund: helles Grau auf Weiss, helles Rosa auf einer rosa Seite, eine Aufhellung im dunklen Theme.
  - Die Kacheln tragen jetzt eine Haarlinie statt einer Fuellung (Stripe-/Linear-Stil), grosseren Radius und ruhigere Beschriftungen: Label kleiner mit Sperrung, Wert groesser.
  - Schatten sind von den Flaechen verschwunden. Die Highlights-Box ist das einzige erhoehte Element der Seite; wenn alles schwebt, schwebt nichts.
  - Zahlen laufen auf `tabular-nums` und fluchten damit untereinander.
  - Ueberschreibbar pro Projekt: `#dbw-immo-suite { --dbw-surface: ...; --dbw-hairline: ...; }` im Child-Theme genuegt.
- Fuer Browser ohne `color-mix` (vor 2023) stehen feste `rgba`-Werte als Rueckfall in `:root`, die per `@supports` ersetzt werden. Auch die sind transluzent und passen sich damit hellen Hintergruenden an.

---

## [2.12.0] - 2026-09-07

Der zweite Teil des OpenImmo-Abgleichs. Nach den Stellplatzpreisen in 2.11.0 kommt jetzt alles dazu, was die Maklersoftware sonst noch strukturiert liefert und bisher im XML liegen blieb. **Wichtig: Damit die neuen Felder ankommen, muss der Bestand einmal komplett neu uebertragen werden (Vollabgleich in der Maklersoftware).**

### Behoben

- **Zustand wurde nie importiert** - Der Importer suchte ein Kindelement `<zustand_art>`, das OpenImmo-Schema fuehrt den Wert aber als Attribut: `<zustand zustand_art="GEPFLEGT"/>`. Das Feld war deshalb bei jedem Objekt leer. Beide Schreibweisen werden jetzt gelesen.
- **Leere Ausstattungs-Elemente galten als "ja"** - Ein `<sauna></sauna>` ohne Inhalt wurde als vorhandene Sauna gewertet. Ab jetzt zaehlt nur ein ausdrueckliches `true`, `1` oder `ja`. Auf betroffenen Objekten koennen dadurch Ausstattungs-Badges verschwinden, die nie stimmten.

### Hinzugefuegt

- **Neuer Abschnitt "Objektdaten"** auf der Detailseite und im PDF-Expose. Zeigt, was gefuellt ist: Objektnummer, Etage, Zustand, Bauart, letzte Modernisierung, Ausstattungsqualitaet, Ausrichtung, verfuegbar ab, Haustiere. Angaben ohne Aussagewert werden weggelassen - "Denkmalgeschuetzt: nein" steht nirgends, das "ja" dagegen schon.
- **Etage** (`<geo><etage>`, `<anzahl_etagen>`) - als "2 von 4" in der Eckdaten-Zeile oben und in den Objektdaten.
- **Objektnummer des Maklers** (`<verwaltung_techn><objektnr_extern>`) - bisher wurde nur die technische OpenImmo-ID importiert, die niemand am Telefon nennen kann. Die Nummer aus der Maklersoftware (z. B. 2026-104) steht jetzt in den Objektdaten.
- **Kaution** (`<preise><kaution>`, `<kaution_text>`) und **Heizkosten** (`<heizkosten>`, `<heizkosten_enthalten>`) bei Mietobjekten in der Highlights-Box und im Expose. Ist der Kautionstext gefuellt ("3 Nettokaltmieten"), gewinnt er ueber den Betrag. Sind die Heizkosten laut Feed in den Nebenkosten enthalten, steht genau das dort.
- **Provisionsangaben vollstaendig** - `courtage_hinweis` (der Freitext, in dem seit der Provisionsteilung die eigentliche Aussage steht), `innen_courtage` und `provisionspflichtig`. Der Hinweis erscheint unter den Highlights und im Expose.
- **Verfuegbar ab** (`<verwaltung_objekt><verfuegbar_ab>` mit `<abdatum>` als Fallback). Der Freitext des Maklers ("nach Absprache") gewinnt ueber das Datum.
- **Letzte Modernisierung** und **Altbau/Neubau** (`<letztemodernisierung>`, `<alter alter_attr>`).
- **Deutlich mehr Ausstattung aus dem Feed** - Gaeste-WC, Kabel-/Sat-TV, Abstellraum, Fahrradraum, Dachboden, Rolllaeden, Wellnessbereich, Sporteinrichtungen, Einbaukueche/offene Kueche/Pantry, Bad-Ausstattung (Dusche, Wanne, Fenster, Bidet), Befeuerung (Gas, Waermepumpe, Pellet ...), Energietyp (KfW 40, Passivhaus, Niedrigenergie), Sicherheitstechnik, Bauweise, Dachform, moebliert/teilmoebliert. Das sind genau die Punkte, die bisher jemand von Hand in den Ausstattungstext getippt hat.
- **Ausstattungsqualitaet** (`<ausstatt_kategorie>`: Luxus, Gehoben, Standard, Einfach) und **Ausrichtung von Balkon/Terrasse** als eigene Angaben in den Objektdaten statt als Badge-Wildwuchs.
- **Zusaetzliche Backend-Felder** im Reiter Preise (Kaution, Heizkosten, Provisionshinweis) und Technik (Etage, letzte Modernisierung, verfuegbar ab) sowie die Objektnummer in den Basisdaten.
- Filter `dbw_immo_objektdaten` fuer die Zeilen des Objektdaten-Blocks.
- **`docs/OPENIMMO-FELDER.md`** - vollstaendige Feldreferenz: jedes gelesene XML-Feld mit Meta-Schluessel und Fundort im Frontend, die Sonderfaelle (Stellplatzpreise, Adressfreigabe, dreiwertige Booleans), was bewusst nicht gelesen wird und warum, plus der Weg zum Neu-Import. Die Datei ist beim Abgleich mit dem Schema entstanden und hat den Zustand-Fehler oben ueberhaupt erst sichtbar gemacht.

### Geaendert

- **Adressfreigabe wirkt jetzt pro Objekt** (`<verwaltung_objekt><objektadresse_freigeben>`). Bisher entschied allein der globale Schalter im Customizer, ob Adressen sichtbar sind. Meldet die Maklersoftware fuer ein Objekt ausdruecklich *keine* Freigabe, bleiben Strasse, Hausnummer, Karte, Kartenmarker im Archiv und die Adresse im strukturierten Schema jetzt ausgeblendet, auch wenn die Daten importiert wurden. Fehlt das Feld im Feed, aendert sich nichts am bisherigen Verhalten. Im Backend steht bei betroffenen Objekten ein Hinweis, warum die Adresse nicht erscheint.
- **Heizungsarten heissen jetzt wie im Deutschen** - Aus dem Badge "Zentral" wird "Zentralheizung", aus "Fussboden" wird "Fussbodenheizung". Vorher wurde der XML-Attributname direkt als Beschriftung benutzt.
- Ausstattungs-Badges werden neu durchnummeriert gespeichert (`array_values`), damit die Liste keine Luecken in den Schluesseln hat.

---

## [2.11.0] - 2026-09-07

### Hinzugefuegt

- **Stellplatzpreise aus OpenImmo** - Ein Kunde hat bemerkt, dass die Website die Stellplaetze zwar zaehlt, aber nie sagt, was sie kosten. Genau dafuer gibt es in OpenImmo einen eigenen Bereich, der bisher komplett ignoriert wurde: `<preise>` enthaelt je Stellplatzart ein Element (`stp_carport`, `stp_duplex`, `stp_freiplatz`, `stp_garage`, `stp_parkhaus`, `stp_tiefgarage`, `stp_sonstige`), jeweils mit `anzahl`, `stellplatzkaufpreis` und `stellplatzmiete`. Der Preis gilt pro Stellplatz, nicht als Summe.
  - Neue Meta-Felder: `stellplatz_preise` (Liste je Art), `stellplatz_kaufpreis_gesamt`, `stellplatz_miete_gesamt` (Anzahl x Preis).
  - **Ausstattung** zeigt statt "Stellplaetze: 2" jetzt "2 Tiefgaragenstellplaetze a 8.000 EUR (Kauf)" - dieselbe Schreibweise wie in onOffice. Mehrere Arten stehen untereinander.
  - **Highlights-Box**: Zeile "Stellplatz-Kaufpreis" bei Kaufobjekten, "Stellplatzmiete" bei Mietobjekten, jeweils als Gesamtbetrag. So haelt es ImmobilienScout24 auch.
  - **PDF-Expose** uebernimmt beides, Detailzeilen bei den Eckdaten und den Gesamtbetrag bei den Preisen.
  - Im Backend stehen die importierten Stellplaetze schreibgeschuetzt im Reiter Preise. Geaendert wird in der Maklersoftware, sonst ueberschreibt sie der naechste Import.
  - Bewusst **nicht** in den Kaufnebenkosten- und Finanzierungsrechner eingerechnet: die Grunderwerbsteuer haengt am Kaufpreis der Immobilie, ein stillschweigend addierter Stellplatz wuerde die Rechnung falsch machen.

### Geaendert

- **Anzahl der Stellplaetze faellt auf die Preis-Angaben zurueck** - Bisher kam die Zahl ausschliesslich aus `<flaechen><anzahl_stellplaetze>`. onOffice fuellt das Feld, andere Maklersoftware nicht immer. Fehlt es, wird die Anzahl jetzt aus den `stp_*`-Elementen summiert.
- Leere `stp_*`-Elemente werden ignoriert. Die meisten Exporte schicken alle sieben Arten mit, auch die ungenutzten.
- Preisangaben mit deutschem Dezimalkomma ("65,50") werden beim Import korrekt gelesen, obwohl das OpenImmo-Schema den Punkt vorsieht.

---

## [2.10.0] - 2026-09-04

### Geaendert

- **Einwilligungstexte nach anwaltlicher Pruefung** (Datenschutz-Audit Kontentiert Legal, 02.09.2026) - Die Checkbox sagte bisher nur "Ich stimme der Datenschutzerklaerung zu". Das nennt weder den Verarbeitungszweck noch erfuellt es die Transparenzpflicht. Neuer Wortlaut in Kontakt- und Expose-Formular:
  - Kontaktformular: *"Ich bin mit der Verarbeitung meiner personenbezogenen Daten zum Zwecke der Kontaktaufnahme entsprechend der Datenschutzerklaerung ausdruecklich einverstanden."*
  - Expose-Anfrage: derselbe Satz, erweitert um die Zusendung des Exposes als zweiten Zweck.
  - Die Datenschutzerklaerung ist im Satz verlinkt, nicht mehr nur daneben erwaehnt.
- **Nachweis der Einwilligung enthaelt jetzt den Wortlaut** - Anfrage-Mail und gespeicherte Anfrage dokumentierten bisher nur "akzeptiert: Ja" mit Zeitstempel. Ein Haken allein belegt nicht, *wozu* eingewilligt wurde (Art. 7 Abs. 1 DSGVO). Der zugestimmte Satz wird jetzt mitgespeichert, in der Anfragen-Detailansicht angezeigt und im Datenschutz-Export nach Art. 15 DSGVO ausgegeben.
- **Karten-Hinweis benennt Empfaenger und Datum** - Aus "Dabei werden Daten an OpenStreetMap uebertragen" wird "Dabei wird Ihre IP-Adresse an die OpenStreetMap Foundation uebertragen".
- **Sichtbare Frontend-Texte mit echten Umlauten** - Formulare, Expose-Ansicht und Meldungen schrieben "Datenschutzerklaerung", "Expose" oder "Hoehe". Auf Screenshots einer Rechtspruefung faellt das auf und wirkt unfertig. Backend-Texte bleiben vorerst unveraendert.

### Hinzugefuegt

- **Zentrale Klasse fuer Rechtstexte** (`Core\Legal`) - Einwilligungstext, Provisionshinweis und Karten-Hinweis lagen inline in drei Templates. Eine geaenderte Formulierung hiess: alle Stellen finden und keine vergessen. Alles kommt jetzt aus einer Quelle, jeder Text ist filterbar:
  - `dbw_immo_legal_consent_text` (Wortlaut je Kontext), `dbw_immo_legal_consent_html` (mit Link)
  - `dbw_immo_legal_provision_text`, `dbw_immo_legal_map_notice`, `dbw_immo_legal_map_prompt`
  - `dbw_immo_legal_privacy_url`
- **Einstellung "Datenschutzerklaerung (URL)"** im neuen Abschnitt Rechtstexte (Reiter Datenschutz, jetzt speicherbar). Leer = die unter Einstellungen > Datenschutz gesetzte WordPress-Seite. Fuer Seiten, deren Datenschutzerklaerung ausserhalb von WordPress liegt.
- **Warnung im Backend, wenn keine Datenschutzerklaerung verlinkt ist** - Ohne Ziel laeuft der Einwilligungstext ohne Link, und die Einwilligung ist angreifbar. Der Hinweis erscheint auf den Immobilien-Seiten mit Direktlink zu beiden Einstellorten.
- **`docs/DATENSCHUTZ.md`** - Uebersicht aller vom Plugin verarbeiteten Daten fuer Datenschutzerklaerung, Verarbeitungsverzeichnis und Rechtspruefung.

---

## [2.9.0] - 2026-08-25

### Geaendert

- **Import-Ueberwachung neu gedacht: Stoerung statt Stille** - Bisher galt "seit 48 Stunden kein neuer Feed" als Warnung. Das ist kein brauchbares Signal: Die Maklersoftware laedt nur bei Aenderungen hoch, ein ruhiges Wochenende sah damit aus wie ein Defekt. Ueberwacht wird jetzt, was tatsaechlich kaputt sein kann.
  - **Stoerung** (loest eine E-Mail aus): abgebrochener Import, fehlendes oder unlesbares Import-Verzeichnis, oder ein automatischer Import, der nicht mehr laeuft.
  - **Hinweis** (nur im Import-Dashboard): einzelne fehlerhafte Objekte, laengere Feed-Stille. Per Einstellung auf E-Mail umstellbar.
- **Neue Einstellung "E-Mails senden bei"** (Reiter Bericht & System): "Nur echten Stoerungen" (Standard) oder "Stoerungen und Hinweisen". Ersetzt den Schalter fuer einzelne Objektfehler aus 2.8.6.
- **Feed-Stille als Hinweis** mit Schwelle in Tagen (Standard 14 statt bisher 48 Stunden, 0 blendet ihn aus) und neutraler Formulierung. Filter `dbw_immo_import_stale_hours` bleibt bestehen.
- **Betreffzeilen sagen jetzt, was los ist:** "Immobilien-Import gestoert" bei einer Stoerung, "Hinweis zum Immobilien-Import" sonst. Frueher hiess beides "benoetigt Aufmerksamkeit".
- Der Hinweis im Backend erscheint bei Hinweisen blau statt gelb.

### Hinzugefuegt

- **Waechter fuer den automatischen Import** - Jeder Lauf hinterlaesst jetzt einen Zeitstempel (`dbw_immo_last_run`), auch wenn es nichts zu tun gab. Damit faellt erstmals auf, wenn der WordPress-Cron gar nicht mehr feuert: Bisher schrieb ein Lauf ohne neue Dateien keinen Eintrag, ein toter Cron sah deshalb genauso aus wie ein ruhiger Feed. Kulanzzeit 6 Stunden, Filter `dbw_immo_cron_grace_hours`. Ein fehlender Zeitplan wird ebenfalls gemeldet.

---

## [2.8.7] - 2026-08-25

### Behoben

- **Die neuen Monitoring-Einstellungen griffen nicht** - Der ImportMonitor las sie aus `dbw_immo_settings`, gespeichert werden die Plugin-Einstellungen aber in `dbw_immo_suite_settings`. Empfaenger, Schwelle und Mail-Verhalten blieben dadurch auf den Standardwerten, die Warnung waere weiter an die WordPress-Admin-Adresse gegangen.

---

## [2.8.6] - 2026-08-25

### Geaendert

- **Import-Warnungen gehen nicht mehr zwangslaeufig an den Kunden** - Die Mail "Immobilien-Import benoetigt Aufmerksamkeit" ging an die WordPress-Admin-Adresse, auf Kundenseiten also an den Kunden. Neue Einstellung "Warnungen an" (Reiter Bericht & System, Abschnitt Import-Ueberwachung) mit eigener Empfaengeradresse; leer = wie bisher die Admin-Adresse. Filter: `dbw_immo_monitor_email`.
- **Einzelne Objektfehler loesen keinen Mail-Alarm mehr aus** - Bisher galt ein Lauf schon dann als Stoerfall, wenn ein einziges Objekt nicht verarbeitet werden konnte (z.B. wegen eines defekten Bildes). Bei einem durchgelaufenen Import mit Objektfehlern erscheint jetzt nur noch der Hinweis im Import-Dashboard, per Einstellung "Bei einzelnen Objektfehlern" wieder auf Mail umstellbar. Ein wirklich abgebrochener Import mailt weiterhin sofort.
- **Stale-Warnung einstellbar** - Die Schwelle "so lange kein Feed mehr verarbeitet" ist jetzt ein Feld (Standard 48 Stunden, 0 schaltet die Warnung ab). Sinnvoll bei Maklersoftware, die nur bei Aenderungen hochlaedt.

---

## [2.8.5] - 2026-08-25

### Behoben

- **Karte startete trotz erkannter Einwilligung nicht** - Auf Seiten mit aggressiver JS-Optimierung (AccelerateWP, WP Rocket) wird das Inline-Skript der Karte in eine verzoegerte `data:`-URL umgeschrieben. Damit gilt die Reihenfolge von `wp_add_inline_script` nicht mehr: Das Karten-Skript lief teilweise vor der Consent-Bruecke, fand `window.dbwImmoMapConsent` noch nicht vor und registrierte sich nirgends. Ergebnis: Consent lag vor, die Bruecke meldete ihn, die Karte blieb trotzdem hinter dem Platzhalter. Beide Seiten nutzen jetzt eine Warteschlange (`window.dbwImmoMapConsentQueue`) und finden sich unabhaengig von der Ladereihenfolge.
- **Karte robust gegen verzoegertes Leaflet** - Ist Leaflet beim Klick auf "Karte laden" noch nicht ausgefuehrt, wartet die Initialisierung jetzt darauf, statt mit einem Fehler abzubrechen.

---

## [2.8.4] - 2026-08-25

### Hinzugefuegt

- **Karten-Service wird im Cookie-Tool automatisch gefunden** - Die Consent-Bruecke liest die Service-Liste von Borlabs Cookie 3.x aus und erkennt den OpenStreetMap-Service selbst, egal wie er benannt ist (Treffer auf "OpenStreetMap" oder "OSM" in Service-ID, Name, Anbieter oder Hosts). Eine passende Service-ID im Customizer ist damit optional. Bewusst streng: Ein allgemeiner Karten-Service wie Borlabs' `maps` (Google Maps) zaehlt nicht, die Einwilligung fuer einen anderen Anbieter ist keine Einwilligung fuer OpenStreetMap. Abschaltbar per Filter `dbw_immo_map_consent_auto_detect`.
- **Einrichtungshilfe in den Plugin-Einstellungen** (Reiter Datenschutz) - Ist Borlabs Cookie aktiv, zeigt das Plugin die fertigen Werte fuer den anzulegenden OpenStreetMap-Service samt Link zur Borlabs-Service-Verwaltung und erklaert, warum der Borlabs-Scanner die Karte nicht selbst findet: Er sieht nur, was ungefragt laedt, und genau das verhindert die Zwei-Klick-Loesung.

---

## [2.8.3] - 2026-08-25

### Behoben

- **Karte lud trotz erteiltem Consent nicht** - Die Borlabs-Anbindung nutzte `BorlabsCookie.checkCookieConsent()`, die API von Borlabs Cookie 2.x. Unter Borlabs 3.x (getestet mit 3.4.2.2) existiert diese Methode nicht mehr, der Aufruf lief ins Leere und der "Karte laden"-Platzhalter blieb auch dann stehen, wenn der Besucher im Banner alles akzeptiert hatte.
- **Consent-Pruefung lief zu frueh** - Optimierer wie WP Rocket / AccelerateWP verzoegern Cookie-Tools bis zur ersten Besucher-Interaktion ("Delay JS"). Die einmalige Pruefung beim Laden der Seite kam damit immer zu frueh. Der Consent wird jetzt zusaetzlich nach der ersten Interaktion erneut geprueft.

### Hinzugefuegt

- **Cookie-Tool-unabhaengige Consent-Bruecke** (`assets/js/map-consent.js`) - Erkennt Borlabs Cookie 3.x und 2.x automatisch, unterstuetzt optional die WP Consent API (Real Cookie Banner, Complianz) und laesst sich ueber `window.dbwImmoMapHasConsent(serviceIds)` an jedes beliebige Tool anbinden. Ohne erkanntes Tool bleibt es bei der bisherigen Zwei-Klick-Loesung, die Karte laedt also nie ungefragt.
- **Customizer: "Consent-Service-ID der Karte"** (Detailansicht, Standard `openstreetmap`) - ID des Karten-Services im Cookie-Tool, mehrere IDs mit Komma moeglich. Wichtig: Der Service muss im Cookie-Tool auch existieren. Borlabs bringt von Haus aus nur `maps` (Google Maps) mit, ein OSM-Service wird von Hand angelegt (Gruppe "Externe Medien").
- **Filter** `dbw_immo_map_consent_service_ids` (Service-IDs) und `dbw_immo_map_consent_api_category` (Kategorie fuer die WP Consent API, standardmaessig leer).

---

## [2.8.2] — 2026-08-21

### Hinzugefuegt
- **Bestaetigungs-E-Mail an Interessenten** — Wer eine Kontakt- oder Expose-Anfrage absendet, bekommt eine freundliche Bestaetigung mit Objektlink und den Kontaktdaten des Ansprechpartners. Der Antwort-an-Header (Reply-To) zeigt auf den Ansprechpartner der Immobilie: Antworten auf die Mail landen also beim Makler, auch wenn die Website ueber eine No-Reply-Adresse (SMTP) versendet. Abschaltbar unter Einstellungen → Darstellung → Kontaktanfragen. Texte folgen der Du/Sie-Einstellung.

### Geaendert
- **Spam-Schutz blockiert keine echten Interessenten mehr** — Bisher galt pauschal: eine Anfrage pro Besucher alle 2 Minuten, egal fuer welches Objekt. Wer direkt nacheinander zwei verschiedene Immobilien anfragen wollte (ein guter Lead!), wurde abgewiesen. Neu: Die 2-Minuten-Sperre gilt nur noch pro Objekt (gegen Doppel-Klicks), dazu ein Stundenlimit von 10 Anfragen pro Besucher gegen Massen-Spam ueber den ganzen Bestand.

---

## [2.8.1] — 2026-08-20

### Behoben
- **Akzentfarbe griff nicht in Bloecken und Shortcodes** — Die Customizer-Farben wurden als eigener Style-Block in den Seitenkopf geschrieben. Auf Seiten, die die Immobilien-Styles erst ueber einen Block laden (z.B. Immo-Grid auf der Startseite), landete das Stylesheet mit seinen Standardfarben NACH den Customizer-Werten und ueberschrieb sie: der Expose-Button war dann blau statt in der Akzentfarbe. Das dynamische CSS haengt jetzt direkt am Stylesheet (wp_add_inline_style) und gewinnt in jedem Lade-Kontext. Nebeneffekt: Auf Seiten ohne Immobilien-Inhalte wird das CSS gar nicht mehr ausgegeben.

---

## [2.8.0] — 2026-08-20

Grosses Release: Korrektheits- und Sicherheits-Fixes nach einem vollstaendigen Review der Import-Schicht (gegen das offizielle OpenImmo-1.2.7-XSD verifiziert) und des restlichen Plugins, dazu ein Schwung neuer Komfort-Features und eine ueberarbeitete Einstellungen-Oberflaeche.

### Hinzugefuegt
- **Wochenbericht per E-Mail** — Jeden Montagmorgen eine Zusammenfassung an den Makler: neue Objekte, Verkaeufe, Anfragen, aktive Objekte und die meistgesehenen Exposes der Woche, inklusive Import-Gesundheit. Empfaenger und An/Aus unter Einstellungen → Bericht & System, dort auch ein "Bericht jetzt testen"-Button.
- **Expose-Aufrufe zaehlen** — Jede Detailseite zaehlt Aufrufe (serverseitig, ohne Cookies, ohne personenbezogene Daten; Crawler und eingeloggte Redakteure werden uebersprungen). Neue sortierbare Spalte "Aufrufe" in der Objektliste (gesamt + diese Woche), Top 3 im Wochenbericht.
- **Testlauf (Vorschau) im Import-Dashboard** — Zeigt vor dem echten Import, was passieren wuerde: neue, aktualisierte und geloeschte Objekte pro Datei, Hash-Uebersprungene, und eine Simulation der Garbage Collection (inklusive Notbremsen-Warnung). Veraendert nichts.
- **Import-Log im Dashboard** — Die letzten 200 Logzeilen sind direkt im Import-Dashboard einsehbar (aufklappbar, mit Aktualisieren-Button), statt nur als Datei auf dem Server.
- **Weiterleitung statt 404** — Detail-URLs von geloeschten oder archivierten Objekten (geteilte Links, Google-Index) leiten jetzt per 301 auf die Referenz-Seite bzw. das Archiv, statt eine Fehlerseite zu zeigen.
- **Status-Meldung an dbw media** — Taeglicher technischer Health-Ping (Plugin-Version, Import-Gesundheit, Objektanzahl; keine personenbezogenen Daten, keine Besucherdaten, nicht-blockierend). Abschaltbar unter Einstellungen → Bericht & System. So faellt ein gestoerter FTP-Feed beim Hersteller auf, bevor der Kunde ihn bemerkt.

### Geaendert (Oberflaeche)
- **Einstellungen-Seite komplett ueberarbeitet** — Vertikale Navigation mit Icons statt Tab-Leiste, Karten-Layout, Toggle-Schalter statt Checkboxen, klebende Speichern-Leiste, Versions-Badge. Neuer Bereich "Bericht & System".

### Behoben
- **DELETE-Aktionen wurden nie erkannt** — Der Import las das Attribut `actiontype`, der OpenImmo-Standard definiert aber `aktionart`. Loeschungen aus der Maklersoftware kamen dadurch nie an: geloeschte Objekte blieben veroeffentlicht. Jetzt wird `aktionart` gelesen (mit `actiontype` und Node-Wert als Fallback fuer nicht-standardkonforme Feeds). Die Standard-Aktion `REFERENZ` setzt das Objekt jetzt auf den Referenz-Status.
- **Vermarktungsart wurde aus Preisen geraten** — Objekte mit "Preis auf Anfrage" bekamen keinen Kauf/Miete-Term und waren im Filter unauffindbar. Jetzt wird primaer das Pflichtelement `<vermarktungsart>` ausgewertet (inkl. Erbpacht und Leasing); die Preis-Heuristik bleibt nur als Fallback.
- **Verbrauchsausweise zeigten keinen Energiekennwert** — Beim haeufigsten Ausweistyp (Verbrauchsausweis) steht der Wert in `energieverbrauchkennwert`, das nie importiert wurde. Damit fehlten GEG-Pflichtangaben im Expose. Der Wert wird jetzt importiert und faellt in das bestehende Anzeige-Feld zurueck. Ein leeres Ausweis-Baujahr ueberschreibt ausserdem nicht mehr das Gebaeude-Baujahr.
- **Keller wurde nie als Ausstattung erkannt** — Der Import las ein nicht existierendes XML-Attribut (`kpiuell` statt `keller`).
- **Ort- und Objektart-Terme sammelten sich an** — Korrigierte ein Makler den Ort oder die Objektart, blieb der alte Begriff zusaetzlich am Objekt haengen (Objekt erschien in zwei Filtern). Terme werden jetzt ersetzt statt angehaengt.
- **Import-Historie im Cron-Pfad zeigte Laufsummen** — Pro Datei stehen jetzt die tatsaechlichen Zahlen, nicht die aufsummierten des ganzen Laufs (betraf auch die Fehler-Erkennung des Import-Monitors).
- **Multi-Anbieter-Feeds im Dashboard-Import** — Der stapelweise Import verarbeitete nur den ersten `<anbieter>`-Knoten einer XML; jetzt alle (wie der Cron-Pfad).
- **Referenz-Seiten-Verknuepfung ging beim Speichern verloren** — Jeder Klick auf "Einstellungen speichern" warf die intern gespeicherte `reference_page_id` weg; die huebschen Referenz-URLs und der Template-Fallback waren dadurch faktisch nie aktiv. Der Wert wird jetzt uebernommen. Die automatisch erstellte Seite heisst ausserdem "Referenzen" statt des Karten-Badge-Texts.
- **404 auf Taxonomie-Seiten direkt nach Plugin-Aktivierung** — Der Aktivierungs-Hook registrierte nur den Post Type, nicht die Taxonomien; deren Permalinks fehlten bis zum manuellen Neuspeichern der Permalinks.
- **Expose-Anfrage: Sperrzeit verbrannte bei Eingabefehlern** — Die 2-Minuten-Sperre wurde schon vor der Validierung gesetzt; wer einen Tippfehler korrigierte, wurde abgewiesen. Die Sperre greift jetzt erst nach erfolgreicher Verarbeitung.
- **Leere Adresse zeigte ein einsames Komma** auf der Detailseite.

### Sicherheit
- **Stored XSS ueber Feed-Daten im JSON-LD geschlossen** — Ein `</script>` in Feed-Daten (Titel, Ausstattung, Kontaktname) konnte aus dem Schema-Block ausbrechen. Die JSON-Ausgabe escapet jetzt HTML-relevante Zeichen.
- **Stored XSS ueber Geo-Koordinaten geschlossen** — Koordinaten aus dem Feed landeten unzureichend maskiert in einem numerischen JavaScript-Kontext der Karten-Initialisierung. Sie werden jetzt hart als Zahlen ausgegeben.
- **Zip-Bomben-Schutz** — Archive mit mehr als 2000 Dateien oder ueber 500 MB entpackter Groesse werden abgewiesen, bevor sie die Hosting-Quota fuellen.
- **Pfad-Containment-Checks gehaertet** — Prefix-Vergleiche akzeptierten Nachbarverzeichnisse mit gleichem Namensanfang.
- **Anfragen-Status erfordert jetzt Bearbeitungsrecht am Datensatz** (statt pauschal `edit_posts`).

### Geaendert
- **Ein gemeinsames Lock fuer beide Import-Wege** — Der stuendliche Cron kann nicht mehr mitten in einem laufenden Dashboard-Import dieselben ZIP-Dateien parallel verarbeiten (Ursache fuer potenzielle Duplikate und verlorene Dateien). Das Lock wird waehrend der Batches verlaengert und laeuft bei Abbruch automatisch aus.
- **Garbage Collection nur noch bei echtem Vollabgleich** — Sie laeuft nur, wenn die Lieferung sich selbst als Vollabgleich deklariert (`<uebertragung umfang="VOLL">`). Teillieferungen koennen den Bestand nicht mehr leerfegen. Zusaetzliche Notbremse: Wuerde ein Lauf mehr als die Haelfte des Bestands (und mehr als 20 Objekte) archivieren, bricht er ab und meldet einen Fehler statt auszufuehren.
- **Zeitbudget fuer den Cron-Import** — Grosse Erstimporte werden nach ~8 Minuten kontrolliert unterbrochen und im naechsten Lauf fortgesetzt (Bild-Deduplizierung macht die Fortsetzung guenstig), statt im Timeout zu sterben.
- **Import-Verzeichnis raeumt sich selbst auf** — Verwaiste Temp-Ordner (aelter als 24 h) und `.processed`/`.skipped`-Dateien (aelter als 14 Tage) werden bei jedem Lauf entfernt.
- **Auto-Update-Checker mit Schutz** — Fehlt das vendor-Verzeichnis im Build, gibt es keine Updates statt einer abgestuerzten Website.
- **Endgueltige Loesch-Aktionen in den Medien-Tools verlangen jetzt eine Bestaetigung** (Papierkorb leeren, Archiv loeschen).
- **DSGVO-Aufraeumlauf der Anfragen ohne Tagesdeckel** — Bisher maximal 100 Loeschungen pro Tag, jetzt wird bis zum leeren Bestand gearbeitet.

---

## [2.7.0] — 2026-08-20

### Behoben
- **Import-Historie zeigte ueberall Nullen** — Der stapelweise Import (der Normalfall ueber das Dashboard) hat die Historie mit fest verdrahteten Nullen beschrieben, obwohl die echten Zahlen waehrend des Laufs mitgezaehlt wurden. Die Tabelle zeigt jetzt pro Datei die tatsaechlich erstellten, aktualisierten und fehlerhaften Objekte. Dafuer werden die Zahlen waehrend des Imports je Datei gefuehrt und beim Abschluss der ZIP zugeordnet.
- **Lose XML-Dateien fehlten in der Historie** — Sie wurden verarbeitet und archiviert, aber nie protokolliert. Jetzt bekommen sie einen eigenen Eintrag.
- **"undefined Immobilien verarbeitet"** — Lief ein Import ohne neue Objekte (alle Dateien unveraendert), gab es keinen Fortschritts-Datensatz und die Abschlussmeldung zeigte "undefined". Sie faellt jetzt auf die Anzahl aus der Warteschlange zurueck und formuliert den Singular korrekt.

### Geaendert
- **Farben im Import-Dashboard** — Der Fortschrittsbalken nutzt jetzt das aktuelle WordPress-Admin-Blau (#3858e9) statt des alten #2271b1 und wechselt am Ende auf ein satteres Gruen (#16a34a). Statuspunkte, Zaehler und die Kacheln der Medien-Seite folgen derselben Palette.

---

## [2.6.2] — 2026-08-19

### Behoben
- **Speicher-Kachel zeigte 0 B** — Gemessen wurde nur der neue Ordner `uploads/immobilien/`. Bilder, die vor v2.6.0 importiert wurden, liegen weiter im Jahr/Monat-Schema und blieben deshalb ungezaehlt. Die Kachel misst jetzt alle Immobilien-Bilder inklusive der erzeugten Bildgroessen, egal wo sie liegen. Der Wert wird zwischengespeichert (12 Stunden) und nach jedem Aufraeum-Lauf neu berechnet.

---

## [2.6.1] — 2026-08-19

### Behoben
- **Missverstaendliche Kacheln auf der Medien-Seite** — Die Zahlen zaehlen Bilder, die Beschriftung ("Aktive Objekte") las sich aber wie eine Objektzahl: Bei 4 Immobilien mit 91 Bildern stand dort "91 aktive Objekte". Die Kacheln heissen jetzt eindeutig ("Bilder gesamt", "Bei aktiven Objekten", "Bei archivierten") und nennen in einer zweiten Zeile die Anzahl der zugehoerigen Objekte.

---

## [2.6.0] — 2026-08-19

### Hinzugefuegt
- **Mediathek bleibt sauber** — Importierte Immobilien-Bilder sind Plugin-Daten, keine redaktionellen Medien. Sie werden jetzt standardmaessig aus der Mediathek und aus der Bildauswahl im Editor ausgeblendet (neue Einstellung "Mediathek entlasten", Import-Tab). In der Listenansicht der Mediathek gibt es dafuer ein Dropdown: ausblenden, nur Immobilien-Bilder, alle Medien. Beim Bearbeiten einer Immobilie bleiben die eigenen Bilder sichtbar, damit sich das Beitragsbild weiter von Hand setzen laesst.
- **Eigener Upload-Ordner je Objekt** — Neue Bilder landen in `uploads/immobilien/<Objekt-ID>/` statt im Jahr/Monat-Schema (Einstellung "Eigener Upload-Ordner"). Damit gehoert jedem Objekt ein Ordner, der beim Loeschen restlos verschwindet. Bereits importierte Bilder bleiben unveraendert liegen und funktionieren weiter.
- **Neue Seite "Immobilien &rarr; Medien"** — Zeigt, wie viele Immobilien-Bilder gespeichert sind und wie sie sich aufteilen (aktive Objekte, archiviert, Papierkorb, verwaist) inklusive Speicherbedarf. Dazu drei Aufraeum-Laeufe in Bloecken: verwaiste Bilder loeschen, Papierkorb endgueltig leeren, archivierte Objekte loeschen. Zusaetzlich ein abgesicherter Komplett-Reset fuer den Wechsel von Demo- auf Echtdaten.
- **Taegliche Selbstreinigung** — Ein neuer Cron loescht verwaiste Bilder automatisch, also solche, deren Immobilie nicht mehr existiert.
- **Aufbewahrung fuer archivierte Objekte** — Neue Einstellung "Archiv aufraeumen nach (Monate)": Objekte, die aus dem OpenImmo-Feed gefallen sind, werden nach der eingestellten Zeit samt Bildern endgueltig geloescht (0 = nie, Empfehlung 12). Ohne diese Grenze waechst der Bestand dauerhaft weiter, weil archivierte Objekte bisher fuer immer liegen blieben. Fuer Objekte, die vor dem Update archiviert wurden, startet die Frist beim ersten Lauf, damit nichts unerwartet verschwindet.

### Geaendert
- **Medien-Aufraeumen haengt nicht mehr an der Lizenz** — Die Loeschroutine war Teil der lizenzpflichtigen Hooks. Lief die Lizenz ab, blieben beim Loeschen einer Immobilie alle Bilder zurueck. Sie laeuft jetzt unabhaengig davon.

---

## [2.5.1] — 2026-08-17

### Geaendert
- **"Zum Expose"-Button folgt der Akzentfarbe** — Der Button auf den Objektkarten nutzte die Hauptfarbe und wechselte erst beim Hover zur Akzentfarbe. Damit sah die Uebersicht anders aus als die Detailseite, deren CTAs schon immer die Akzentfarbe verwenden. Die Customizer-Einstellung heisst "Akzentfarbe (Buttons/Links)" und steuert jetzt auch diesen Button; beim Hover wird er dezent abgedunkelt.
- **Neutrale Button-Schatten** — Die Schatten unter "Zum Expose" und den Detailseiten-CTAs waren auf die alten Standardfarben festgelegt (blau bzw. dunkelblau) und wirkten unter einer frei gewaehlten Akzentfarbe fehlfarbig. Sie sind jetzt neutral und passen zu jeder Farbe.

---

## [2.5.0] — 2026-08-17

### Hinzugefuegt
- **Detailseiten fuer verkaufte Objekte abschaltbar** — Neue Einstellung "Detailseiten deaktivieren" (Referenzen-Tab, standardmaessig aus). Ist sie aktiv, bekommen Objekte mit Status "verkauft" oder "referenz" keine eigene Unterseite mehr: Karten und Kartenmarker werden nicht mehr verlinkt, der Expose-Button entfaellt, und Aufrufe alter URLs landen per 302 auf der Referenz-Seite (ersatzweise im Archiv). Nach dem Verkauf ist das Expose ohnehin eine Sackgasse, das spart duenne Seiten im Index.

### Behoben
- **Leerer Objekttitel** — Liefert die Maklersoftware ein leeres `<objekttitel/>` (onOffice tut das), blieb der Beitragstitel leer und die Objektliste zeigte "(kein Titel)". Der Fallback "Immobilie <ID>" greift jetzt auch bei leerem Element, nicht nur bei fehlendem.

- **Update-Checker** — Zeigte noch auf den alten Repository-Namen (`dbw-immo-suite`), das Repository heisst inzwischen `Immo-Suite`. Damit fand die Update-Suche im Plugin-Verzeichnis keine neuen Versionen mehr.

### Dokumentation
- **Anleitung onOffice** — Neue `docs/ANLEITUNG-ONOFFICE.md`: FTP-Einrichtung in Plesk, Portalanbindung in onOffice (Menuepfad, Zugangsdatencheck, Vollabgleich, Portalgruppen), Adressfreigabe, Import-Pfad in WordPress und der Ablauf fuer verkaufte Objekte als Referenz.

---

## [2.4.1] — 2026-08-11

### Behoben
- **Energiekosten-Checkbox** — Inkonsistenter Default: Checkbox "Geschaetzte Heizkosten anzeigen" zeigte visuell "aus", aber der Rechner wurde trotzdem angezeigt, wenn die Einstellung nie gespeichert wurde. Default jetzt konsistent (checked = an, passend zum Renderer-Default).

---

## [2.4.0] — 2026-07-03

Polish-Release: Das Kauf- und Bedienerlebnis zieht mit dem Frontend gleich.

### Hinzugefuegt
- **Einrichtungs-Checkliste** — Nach der Aktivierung fuehrt eine Checkliste im Import-Dashboard durch die 4 Schritte (Lizenz aktivieren, Import-Pfad pruefen, ersten Import ausfuehren, Design im Customizer anpassen) mit Live-Haekchen und Direktlinks. Ausblendbar; dezenter Hinweis in der Objektliste, solange die Einrichtung offen ist.
- **Import-Monitoring mit Alarm** — Schlaegt der letzte Import fehl oder kam laenger als 48h kein Feed an (Filter `dbw_immo_import_stale_hours`), erscheint eine Admin-Warnung auf allen Immo-Seiten und der Admin bekommt max. 1 Mail pro Tag. Ein kaputter FTP-Upload faellt damit sofort auf statt nach Wochen.
- **Cron-Status im Import-Dashboard** — "Naechster automatischer Import: 14:00 (in 23 Minuten) · Letzter Lauf: vor 2 Stunden — 3 neu, 1 aktualisiert" mit Status-Ampel direkt ueber dem Import-Button.
- **Merkliste auf der Detailseite** — Herz-Button neben Teilen/PDF in der Galerie, gleiche Liste und Tab-Sync wie auf den Karten.
- **Intent-Vorauswahl im Kontakt-Modal** — Buttons koennen das Modal direkt mit vorgewaehltem Anliegen in Schritt 2 oeffnen (`data-dbw-intent`). Der Finanzierungsrechner hat jetzt einen CTA "Finanzierung unverbindlich anfragen", der das Modal mit Anliegen "Preis/Finanzierung" oeffnet.
- **CTA in der Highlights-Box** — "Immobilie anfragen" direkt in der sticky Sidebar-Box: Preis und Aktion in einem Blickfeld.

### Geaendert
- **Minifizierte Assets** — Alle Frontend-Scripts und das Stylesheet laden als .min-Builds (JS ~50% kleiner). Neuer Build-Schritt `npm run minify` (esbuild); mit `SCRIPT_DEBUG` laden weiterhin die lesbaren Quellen.
- **Inline-Styles ausgelagert** — ~40 style-Attribute und der Style-Block aus dem Single-Template sind in benannte Klassen in frontend.css umgezogen (Highlights-Box ueber CSS Custom Properties, Galerie-Buttons, Ansprechpartner-Karte, Lightbox). Detailseite ist damit sauber per Child-Theme/Customizer stylebar.
- **Breakpoints vereinheitlicht** — Media Queries nutzen jetzt durchgaengig die Stufen 480/640/768/1024 (vorher zusaetzlich 600/900); konsistenteres Umbruchverhalten auf Tablets.
- **Preisfilter kontextsensitiv** — Die von/bis-Eingabefelder steppen bei Miet-Portfolios in 100er- statt 1000er-Schritten (folgt der Histogramm-Skala).

---

## [2.3.0] — 2026-07-03

### Hinzugefuegt
- **Anfragen-Inbox** — Kontakt- und Expose-Anfragen werden jetzt zusaetzlich zur E-Mail im Backend gespeichert (neuer Menuepunkt "Anfragen" unter Immobilien). Landet eine Mail im Spam, ist der Lead nicht mehr verloren. Die Speicherung passiert VOR dem Mailversand.
  - **Listenansicht** mit Kontaktdaten, farbigem Anliegen-Badge (Besichtigung, Mehr Infos, Preis/Finanzierung, Rueckruf, Expose), Objekt-Link und Status-Dropdown direkt in der Liste (AJAX, ohne Seitenwechsel). Status-Filter oberhalb der Liste.
  - **Status-Workflow** — Neu / Kontaktiert / Erledigt. Neue Anfragen sind rot markiert; Zaehler-Badge am Menuepunkt und neue Kachel "Neue Anfragen" im Dashboard-Widget (inkl. Anfragen-Button).
  - **Detailansicht** mit allen Anfrage-Daten (inkl. Wunschtermin/Rueckrufzeit/Finanzierungsstatus, bevorzugtem Kontaktweg, Quelle und Consent-Zeitstempel), Objekt-Verlinkung und Status-Pflege.
  - **DSGVO eingebaut**: Automatische Loeschung nach konfigurierbarer Frist (Standard 180 Tage, 0 = nie; taeglicher Cron). Gespeicherte Anfragen sind an den WordPress-Datenschutz-Export und die Loeschung nach Art. 15/17 DSGVO angebunden (Privacy-Exporter/Eraser jetzt mit echten Daten). Bei Deinstallation werden alle Anfragen geloescht.
  - **Einstellungen** unter Darstellung > Kontaktanfragen: Inbox an/aus (Standard: an) und Loeschfrist in Tagen.
  - **Datenschutz-Tab angepasst** — Der kopierbare Textbaustein erwaehnt die Speicherung und Loeschfrist automatisch passend zur Einstellung.
- Anfragen koennen nicht manuell angelegt werden (nur durch die Formulare) — die Inbox bleibt eine saubere Lead-Liste.

---

## [2.2.0] — 2026-07-03

Audit-Release: Ergebnis des Voll-Audits (Sicherheit, Performance, DSGVO, Frontend/UX) vom 2026-07-03. Alle kritischen und wichtigen Findings behoben.

### Sicherheit / Datenschutz
- **Karten-Consent-Default korrigiert (wichtig)** — Die Objektkarte auf der Detailseite lud OpenStreetMap-Tiles ohne Einwilligung, solange der Customizer nie gespeichert wurde (Template-Default `false` statt `true`). Jetzt greift die Zwei-Klick-Loesung auch auf frischen Installationen.
- **Kontaktformular gehaertet** — Anfragen sind nur noch fuer veroeffentlichte Objekte moeglich (vorher liessen sich Entwuerfe/private Objekte enumerieren); Rate-Limit haengt jetzt nur an der IP und ist nicht mehr per wechselnder E-Mail-Adresse umgehbar.
- **Consent-Protokollierung** — Anfrage-Mails (Kontakt + Expose) enthalten jetzt einen Zeitstempel der Datenschutz-Zustimmung als Nachweis nach Art. 7 DSGVO.
- **Neuer Einstellungs-Tab "Datenschutz"** — Uebersicht, was das Plugin technisch macht, kopierbarer Textbaustein fuer die Datenschutzerklaerung der Website und Betreiber-Hinweise (AVV, Speicherdauer).

### Behoben
- **Kontaktformular & PDF-Expose funktionieren jetzt auf gecachten Seiten** — Nonces im Seiten-HTML liefen nach 12-24h ab; mit Page-Caching (WP Rocket etc.) schlugen Anfragen und der PDF-Download danach still fehl. Die Modals holen sich beim Oeffnen einen frischen Nonce per AJAX, der PDF-Link nutzt eine nicht ablaufende HMAC-Signatur (alte Nonce-Links bleiben uebergangsweise gueltig). Bei abgelaufener Sitzung gibt es jetzt eine verstaendliche Fehlermeldung statt "-1".
- **Autoload-Leak beim Import** — Pro ZIP-Dateiname wurde eine dauerhaft autogeladene Option angelegt (bei Zeitstempel-Dateinamen der Maklersoftware unbegrenzt wachsend). Alle Hashes liegen jetzt in EINER nicht autogeladenen Option (max. 20 Eintraege), Altbestand wird automatisch migriert. Import-Historie ebenfalls auf autoload=false.
- **uninstall.php vervollstaendigt** — Preis-Histogramm- und Preis/m²-Transients (inkl. Timeout-Zeilen) und Rate-Limit-Transients werden jetzt entfernt.
- **Preis-Histogramm invalidiert jetzt auch bei Papierkorb/Loeschen** (vorher bis zu 6h veraltet).
- **Ansichts-Wiederherstellung ohne Aufblitzen (FOUC)** — Gespeicherte Listen-/Kartenansicht wird jetzt vor dem ersten Paint angewendet statt nach DOMContentLoaded.
- **Skeleton-Karten haben jetzt exakt die Hoehe echter Karten** (280px statt 220px) — kein Layout-Sprung mehr beim Filtern.
- **Merkliste synchronisiert zwischen Tabs** (storage-Event).
- **Lightbox: schnelles Blaettern laedt keine Zwischenbilder mehr** (Timeout-Cleanup); Bildzaehler mit aria-live.

### Geaendert (Performance)
- **Import 5-10x schneller** — Pro AJAX-Request werden jetzt 8 Immobilien verarbeitet statt 1 (weniger WP-Bootstrap- und XML-Parse-Overhead); Fortschrittsanzeige unveraendert live.
- **Dashicons-Font entfernt** — Alle Frontend-Icons sind jetzt Inline-SVGs. Spart ~85KB (Icon-Font + CSS) und einen Request fuer jeden Besucher.
- **Alle Frontend-Scripts laden mit defer** (WP 6.3 Script-Strategie).
- **Karten-Marker nur noch bei sichtbarer Kartenansicht** — Filter-Requests berechnen die bis zu 200 Marker-Payloads nicht mehr mit, wenn niemand die Karte nutzt; beim Oeffnen der Karte werden sie nachgeladen.
- **"Aehnliche Objekte" spart ~10 Queries pro Detailseite** (Meta/Term-Cache-Priming wieder aktiv, no_found_rows).
- **Garbage Collection ohne N+1** — Eine Meta-Cache-Query statt einer Query pro Objekt.

### Geaendert (UX / A11y)
- **AJAX-Filter: Retry + Toast statt hartem Reload** — Bei Netzwerk-Hicksern wird einmal still erneut versucht, danach werden die letzten Ergebnisse wiederhergestellt und ein Hinweis angezeigt. Ueberholte Requests werden per AbortController abgebrochen.
- **Ergebniszaehler mit aria-live** — Screenreader bekommen "23 Immobilien gefunden" jetzt mit.
- **Status-Badges WCAG-AA-konform** — Verkauft/Referenz/Reserviert und Preis/m²-Badges mit dunkleren Farben (Kontrast >= 4.5:1).
- **Filter-Chips mit aria-label** ("Filter X entfernen"), Sortier-Select mit Label, Sektions-Nav-Label uebersetzbar.
- **Modal-Inputs mit sichtbarem Tastatur-Fokus** (:focus-visible).
- **Smooth-Scrolling respektiert prefers-reduced-motion** (Filter, Galerie, Sektions-Navigation).
- **Scroll-Spy ohne Jank** — Aktiver Nav-Punkt wird nur noch bei Wechsel gescrollt statt in jedem Frame.

---

## [2.1.3] — 2026-06-18

### Behoben
- **Fatal Error in Grid-Block Empty-State** — `self::render_empty_state()` korrigiert zu `CardRenderer::render_empty_state()` (Methode liegt in CardRenderer, nicht im GridBlock).

---

## [2.1.2] — 2026-06-18

### Geaendert
- **Gestylte Empty-State-Box** — Wenn keine Immobilien oder Referenzen fuer einen Standort vorhanden sind, wird jetzt eine SaaS-artige Box mit Icon, Titel und Beschreibungstext angezeigt statt eines einfachen Textabsatzes. Zentrale `CardRenderer::render_empty_state()`-Methode fuer alle Bloecke und Shortcodes.

---

## [2.1.1] — 2026-06-18

### Behoben
- **Empty-State fuer Grid-Block & Shortcodes** — Wenn keine Immobilien fuer den aktuellen Filter/Ort vorhanden sind, wird jetzt eine gestylte Hinweismeldung angezeigt statt leerer Ausgabe.

---

## [2.1.0] — 2026-06-18

### Hinzugefuegt
- **Dynamische Ort-Quelle fuer Grid & Referenzen** — Neuer Toggle "Ort automatisch aus aktueller Seite" im Inspector. Der Ort wird zur Laufzeit aus der aufgerufenen Seite ermittelt (Taxonomie-Archiv, Post-Meta/ACF-Feld oder zugewiesener Ort-Term). Ideal fuer GP-Elements-Templates auf `standort`-CPTs, bei denen ein Template automatisch die Immobilien des jeweiligen Standorts anzeigt.
- **Shortcode-Parameter `location="current"`** — Fuer `[dbw_immo_grid]` und `[dbw_immo_references]`: Statt eines festen Ort-Slugs wird der Ort dynamisch aus dem Seitenkontext bezogen.
- **Zentraler LocationResolver** (`src/Frontend/LocationResolver.php`) — Wiederverwendbare Klasse mit 3-stufiger Aufloesung (Tax-Archiv → Meta/ACF → zugewiesener Term). Ohne ACF funktionsfaehig via `get_post_meta()`.
- **Filter `dbw_immo_resolved_location`** — Erlaubt Themes/Kunden, den aufgeloesten Ort-Slug zu ueberschreiben.
- **Filter `dbw_immo_location_meta_key`** — Aendert den gelesenen Meta-Key (Default: `ort_name`).

---

## [2.0.5] — 2026-06-13

### Geaendert
- **Editor-Platzhalter statt leerer Vorschau** — Beide Bloecke (Immo Referenzen, Immo Grid) zeigen im Editor jetzt einen sauberen Platzhalter mit Titel und Hinweis statt eines leeren weissen Feldes. Die Immobilien-Karten werden weiterhin im Frontend gerendert.
- **Kategorie-Icon entfernt** — Das Haus-Icon neben "Immo Suite" im Block-Inserter wurde entfernt, da die einzelnen Bloecke bereits eigene Gradient-Icons haben.

---

## [2.0.4] — 2026-06-13

### Behoben
- **Referenzen-Block: Status-Filter zeigte nicht alle Immobilien** — Die Sortierung nach Verkaufsdatum erzeugte einen INNER JOIN, der Immobilien ohne Verkaufsdatum (Status "Reserviert" oder "Referenz") ausschloss. Sortierung jetzt nach Veroeffentlichungsdatum, alle gefilterten Status werden korrekt angezeigt.
- **Referenzen-Block: Leere Seite ohne Hinweis** — Wenn keine Referenzen vorhanden sind, wird im Frontend jetzt "Aktuell sind keine Referenzen verfuegbar." angezeigt statt einer leeren Seite.

### Geaendert
- **Block-Titel gekuerzt** — "DBW Immo Referenzen" und "DBW Immo Grid" heissen jetzt "Immo Referenzen" und "Immo Grid".
- **Block-Icons mit Marken-Gradient** — Beide Bloecke verwenden jetzt Custom-SVG-Icons mit dem dbw-media-Gradient (5-Stop, rot bis blau) statt generischer Dashicons.

---

## [2.0.3] — 2026-06-11

### Geaendert
- **Sektions-Navigation: automatische Header-Erkennung** — Die Sticky-Leiste misst jetzt selbst die Hoehe des fixen Theme-Headers (inkl. Admin-Bar, auch gestapelt) und dockt buendig darunter an. Der Customizer-Wert "Abstand nach oben" ist davon wieder entkoppelt (die Kopplung aus 2.0.2 erzeugte bei grossen Abstaenden eine sichtbare Luecke, durch die Content scrollte). Funktioniert ohne Konfiguration in jedem Theme; Neumessung bei Scroll/Resize (Shrinking-Header).
- **Neue Customizer-Option "Sektions-Navigation"** — Oben (sticky, Standard), Unten (schwebende Pill am unteren Bildschirmrand, nie Header-Konflikte) oder Ausblenden.

### Behoben
- **Stacking-Probleme** — Highlights-Sidebar konnte die Sektions-Leiste ueberlappen; Leaflet-Karten (z-index bis ~1000) konnten ueber der Leiste liegen. Karten-Container sind jetzt isoliert, die Leiste liegt zuverlaessig darueber.

---

## [2.0.2] — 2026-06-11

### Behoben
- **Theme-Bleed-Schutz fuer Karten** — Themes wie Astra stylen nackte `<article>`-Elemente (Padding, Margin, max-width); die Immobilien-Karten pinnen diese Eigenschaften jetzt explizit (`padding: 0` etc.) und sehen in jedem Theme identisch aus.
- **Sticky-Stosskante bei fixen Theme-Headern** — Der Customizer-Wert "Abstand nach oben" (Detailansicht) wirkt jetzt zusaetzlich als Offset fuer die Sektions-Navigation und die Highlights-Sidebar. Beide verschwinden damit nicht mehr hinter sticky Theme-Headern; Anker-Sprungziele beruecksichtigen den Offset ebenfalls.

---

## [2.0.1] — 2026-06-11

### Hinzugefuegt
- **Lizenz anfragen** — Wer noch keinen Schluessel hat, kann die Lizenz direkt anfragen: Button im Lizenz-Tab und Link in der Admin-Notice oeffnen das E-Mail-Programm mit vorformulierter Anfrage an technik@dbw-media.de (inkl. Website-URL).

### Behoben
- **Karten-Typografie auf kleinen Phones** — Titel, Preis und "Zum Exposé"-Button auf den Archiv-Karten waren auf iPhone-SE-Breite zu gross und brachen um; jetzt kompaktere Groessen unter 480px.

---

## [2.0.0] — 2026-06-11

Grosses UI/UX-Release: Das Frontend fuehlt sich jetzt wie eine moderne App an — Filtern ohne Reload, Micro-Interactions, nahtlose Uebergaenge. Jedes Feature wurde einzeln committet und ist gezielt revertierbar.

### Filter 2.0 (Archiv)
- **AJAX-Filterung ohne Seiten-Reload** — Ergebnisse aktualisieren live mit Skeleton-Loading und gestaffeltem Card-Reveal. URL wird per pushState synchronisiert (Vor/Zurueck funktioniert), ohne JS faellt alles auf das klassische GET-Formular zurueck.
- **Preis-Slider mit Portfolio-Histogramm** — Dual-Range-Slider, dahinter die Preisverteilung der eigenen Objekte (20 Buckets, 6h-Cache, automatische Invalidierung beim Speichern). Wechselt den Datensatz je nach Kauf/Miete-Auswahl.
- **Aktive Filter als Chips** — entfernbar per Klick, inkl. "Alle zuruecksetzen", auch serverseitig gerendert.
- **Zimmer-Schnellauswahl** als Pills (Alle, 1+ bis 5+) statt Zahlenfeld.
- **Ort-Autocomplete** ueber die Ort-Taxonomie (natives datalist).
- **Live-Ergebniszahl** im Such-Button ("23 Objekte anzeigen").
- **Kartenansicht synchronisiert** — Marker aktualisieren sich mit jedem Filtervorgang.
- Sortierung und Pagination laufen ebenfalls per AJAX.

### Detailseite
- **Sticky Sektions-Navigation** mit Scroll-Spy (Beschreibung · Ausstattung · Lage · ...) und Lesefortschritts-Balken — automatisch aus den vorhandenen Sektionen gebaut.
- **Galerie-Upgrade** — Bildzaehler "3/17", bildgenaue Pfeil-Navigation, aktives Thumbnail markiert + mitgescrollt, Pfeiltasten-Steuerung.
- **Bild-Morph beim Seitenwechsel** — das geklickte Kartenbild morpht per Cross-Document View Transition in das Hero-Bild der Detailseite (und zurueck beim Back-Button). Kein Root-Crossfade (das war der Flicker von v1.15.4).
- **Count-up-Animationen** — Eckdaten zaehlen beim Scrollen hoch; Finanzierungsrechner-Werte gleiten beim Slider-Ziehen statt zu springen.

### Micro-Interactions & Feedback
- **Toast-System** — dezente Benachrichtigungen unten ("Zur Merkliste hinzugefuegt", "Link kopiert"), aria-live, ueber der Sticky-Bar.
- **Herz-Animation** — Bounce + Burst-Ring beim Merken (Twitter-Like-Style).
- **Teilen-Button** — Clipboard-Fallback mit Toast statt alert() auf Desktop.
- **Empty States** — "Keine Immobilien gefunden" mit Illustration, Reset-Button und 3 aktuellen Objekten als Vorschlag; Merkliste mit Herz-Illustration.

### Admin
- **Objektliste aufgewertet** — Vorschaubild, Status-Pill (Aktiv/Reserviert/Verkauft/Referenz), Preis, PLZ+Ort, Objektart und Vollstaendigkeits-Check (fehlendes Bild / Geo-Daten / Energieausweis). Preis und Ort sortierbar.
- **Dashboard-Widget** — Portfolio-Zaehler nach Status, letzter Import mit Status-Ampel, Schnellzugriffe.

Alle Animationen respektieren `prefers-reduced-motion`.

---

## [1.18.1] — 2026-06-11

### Behoben (Responsive / Mobile)
- **Horizontaler Overflow im Archiv** — Die Archiv-Toolbar (Merkliste + View-Switcher + Sortierung) brach auf schmalen Screens nicht um und zwang die Seite auf ~540px Breite; der Browser zoomte raus und alles wirkte zu gross. Header-Bar und Controls wrappen jetzt, Sortier-Select wird auf Mobile flexibel.
- **Dashicons fuer Besucher** — View-Switcher-, Filter- und Standort-Icons waren fuer nicht eingeloggte Besucher leere Kaestchen (WordPress laedt dashicons nur mit Admin-Bar). Dashicons sind jetzt Dependency des Frontend-Styles.
- **Merkliste: unsichtbare Karten** — Per AJAX geladene Merklisten-Karten umgingen die Entrance-Animation (IntersectionObserver) und blieben bei opacity:0 haengen. Sie werden jetzt direkt sichtbar geschaltet.
- **Titel-Groessen** — `dbw-single-title` und Archiv-`page-title` skalieren jetzt fluid per `clamp()` (vorher fix 2.5rem) inkl. Silbentrennung fuer lange deutsche Woerter.
- **Doppelter Seitenrand** — Horizontales Container-Padding auf Detailseite entfernt; den Seitenrand liefert das Theme. Inline-Styles am Archiv-Container in CSS ueberfuehrt.
- **Sticky-CTA-Bar** — Preis links, "Anfragen" rechts; WhatsApp-Icon aus der Bar entfernt (Floating-Button existiert weiterhin). Floating-Button rueckt auf Mobile ueber die Bar (96px Abstand).
- **Kontakt-Modal mittig** — Bottom-Sheet-Verhalten auf Mobile entfernt; das Modal ist jetzt sauber zentriert (dvh-basierte Maximalhoehe).
- **Energie-Sektion** — Label und Wert kollidierten in den Tabellenzeilen (fehlender Abstand); jetzt mit Gap und rechtsbuendigem Umbruch. Energieskala (A+ bis H) kompakter auf Mobile, Container-Padding reduziert.
- **Key-Facts als 2er-Grid** — Wohnflaeche/Zimmer/Grundstueck/Nutzflaeche auf Mobile zweispaltig statt als lange Einzelspalten-Liste.
- **Galerie-Pfeile** — Auf Mobile naeher am Rand (10px) fuer mehr Bildflaeche.

---

## [1.18.0] — 2026-06-10

### Hinzugefuegt
- **Merkliste (Favoriten)** — Herz-Button auf allen Immobilien-Karten (Archiv, Bloecke, Shortcodes). Gemerkte Objekte werden im localStorage des Besuchers gespeichert (kein Account, keine Cookies, DSGVO-neutral). Neuer "Merkliste"-Button in der Archiv-Toolbar mit Zaehler zeigt die gemerkten Objekte als Karten-Grid (AJAX, nur veroeffentlichte Objekte). Geloeschte/deaktivierte Objekte werden automatisch aus der Merkliste entfernt. Customizer-Toggle "Merkliste (Favoriten-Herz) anzeigen".
- **Kartenansicht im Archiv** — Dritter Button im View-Switcher (Kachel/Liste/Karte). Zeigt alle Objekte des aktuellen Filters (bis 200) als Marker auf einer OpenStreetMap-Karte (Leaflet, lokal gebuendelt) mit Popup (Bild, Titel, Preis, Link) und automatischem Zoom auf alle Marker. Respektiert den Karten-Consent (Borlabs-Integration wie auf der Detailseite). Automatisch deaktiviert, wenn "Adresse anzeigen" aus ist (Marker wuerden den Standort verraten). Customizer-Toggle "Kartenansicht im Archiv anzeigen".

---

## [1.17.1] — 2026-06-10

### Sicherheit
- **Expose-Anfrage: Status-Check** — Anfragen sind nur noch fuer veroeffentlichte Immobilien moeglich. Vorher konnten per ID-Iteration Drafts/private Objekte erkannt und Mails mit deren Titel ausgeloest werden.
- **Expose-Anfrage: Rate-Limit gehaertet** — Limit haengt jetzt nur noch an der IP (vorher umgehbar ueber beliebige E-Mail-Adressen) und wird direkt nach dem Check gesetzt (Race Condition bei parallelen Requests geschlossen).
- **Zip-Slip-Check erweitert** — Blockt jetzt auch Windows-Laufwerkspfade (`C:\`), UNC-Pfade und unlesbare ZIP-Eintraege.
- **Import-Log mit unratbarem Dateinamen** — `import.log` heisst jetzt `import-<hash>.log` (Hash aus Site-Keys), damit das Log auch auf NGINX/LiteSpeed (kein .htaccess-Support) nicht abrufbar ist.
- **Reply-To RFC-5322-Quoting** — Name im Reply-To-Header wird in Kontaktformular und Expose-Anfrage jetzt gequotet (Sonderzeichen wie Kommas konnten den Header malformen).
- **distanz_-Meta-Keys sanitisiert** — XML-Attribut `distanz_zu` laeuft beim Import jetzt durch `sanitize_key()`.

### Behoben
- **Lizenz deaktivierte sich selbst** — Das Lizenzfeld wurde mit dem gespeicherten SHA256-Hash vorbefuellt; erneutes Klicken auf "Aktivieren" validierte den Hash als Key, schlug fehl und loeschte den Lizenzstatus. Feld ist jetzt leer, aktiver Key wird maskiert angezeigt. Speicherung nutzt jetzt dieselbe Kanonisierung wie die Validierung (strtoupper/trim). Bestandsinstallationen mit Klartext-Key in der DB werden automatisch auf Hash migriert. Toter `register_setting`-Call entfernt (haette Klartext-Speicherung via options.php erlaubt).
- **"Adresse ausblenden" wirkt jetzt ueberall** — Schema.org JSON-LD gab trotz aktiviertem Toggle weiterhin Strasse und Geo-Koordinaten im Quelltext aus; das PDF-Expose enthielt die Strasse. Beides respektiert jetzt den Customizer-Schalter (Expose zeigt nur noch PLZ/Ort).
- **Leaflet-Enqueue in wp_enqueue_scripts** — CSS/JS der Karte wurde mitten im Template (nach `wp_head()`) enqueued und konnte je nach Theme nicht laden. Jetzt regulaer im Hook, conditional auf Detailseite + Geo-Daten + Karten-/Adress-Toggle.
- **Expose-Modal unabhaengig vom Kontakt-Modal** — Der Expose-Anfrage-Button funktionierte nur, wenn auch das Kontakt-Modal im DOM war (Early Return im JS). Beide Modals sind jetzt entkoppelt, fehlende Elemente crashen das Script nicht mehr.
- **Lightbox haengt nicht mehr bei 404-Bildern** — `onerror`-Handler ergaenzt; Close-Button wird jetzt ueber eine eindeutige Klasse statt `[aria-label]` selektiert.
- **Finanzrechner robust gegen fehlende DOM-Elemente** — Safe-Setter mit Null-Checks fuer alle 30 Output-Zugriffe.
- **Accessibility: Fokus-Ringe im Modal** — `.dbw-modal__close`, `.dbw-step__back` und Toolbar-Select zeigen bei Keyboard-Fokus jetzt einen sichtbaren Fokus-Ring (`:focus-visible`).
- **Uninstall-Cleanup** — Neue Customizer-Settings `dbw_immo_single_show_address` und `dbw_immo_single_show_expose_request` werden mit entfernt.

### Geaendert
- **i18n: ~77 Strings uebersetzbar gemacht** — Hardcodierte deutsche UI-Strings in `single-immobilie.php` (31) und `expose.php` (46) sind jetzt in `__()`/`esc_html_e()` gewrappt.
- **CSS-Scoping** — `.dbw-cta-phone` und `.dbw-filter-content` (reduced-motion) jetzt unter `#dbw-immo-suite` gescoped; totes Font-Awesome-`content` entfernt.
- **Performance: Infrastruktur-Score memoiert** — `calculate()` lief pro Seitenaufruf doppelt (Enqueue + Render), Ergebnis wird jetzt pro Request gecacht.
- **Filter-Inputs** — Escaping erfolgt jetzt bei der Ausgabe statt bei der Zuweisung (WP-Konvention).

---

## [1.17.0] — 2026-06-09

### Hinzugefuegt
- **Expose-Anfrage Button** — Optionaler CTA "Expose anfordern" auf der Detailseite (Customizer-Toggle) mit kompaktem Modal: Name, E-Mail, Telefon, Pflicht-Checkboxen fuer Datenschutz und Provisionshinweis (rechtssicher, Text in den Einstellungen konfigurierbar). Versand per Mail an die Kontaktperson, Honeypot + Rate-Limiting.
- **Adresse ausblenden** — Neuer Customizer-Toggle "Adresse anzeigen". Wenn deaktiviert, werden Adresszeile und Karte auf der Detailseite ausgeblendet (fuer diskrete Vermarktung).

---

## [1.16.2] — 2026-06-09

### Geaendert
- **Karten-Consent Default auf AN** — OSM-Tiles uebertragen die IP-Adresse an OSMF-Server. Consent-Placeholder ist jetzt standardmaessig aktiviert (DSGVO Art. 6(1)(a), LG Muenchen I). Customizer-Label aktualisiert mit DSGVO-Hinweis.

### Behoben
- **Accessibility: aria-expanded** — Filter-Toggle-Button aktualisiert jetzt `aria-expanded` nach Klick (Screen-Reader bekommen korrekten Status).
- **Accessibility: aria-pressed** — View-Switch-Buttons (Grid/Liste) aktualisieren `aria-pressed` bei Wechsel.
- **date_i18n() Escaping** — Verkaufsdatum in CardRenderer wird jetzt mit `esc_html()` ausgegeben.

---

## [1.16.1] — 2026-06-09

### Sicherheit
- **Zip-Slip Protection** — ZIP-Extraktion prueft jetzt alle Eintrags-Pfade auf `..` und fuehrende `/` bevor extrahiert wird. Manipulierte ZIPs koennen keine Dateien mehr ausserhalb des Zielverzeichnisses schreiben.
- **XSS via Post-Titel** — `the_title()` durch `esc_html(get_the_title())` ersetzt in der Detailseite.
- **Lizenzschluessel gehasht in DB** — Aktivierte Keys werden als SHA256-Hash statt Klartext in `wp_options` gespeichert.
- **CC-Email Sanitisierung** — `contact_cc_email` wird jetzt im `sanitize()`-Callback mit `sanitize_email()` bereinigt.

### Behoben
- **Accessibility: Focus-Indikatoren** — `outline:none` nur noch auf `:focus:not(:focus-visible)`. Keyboard-Navigation zeigt jetzt sichtbare Fokus-Ringe (`focus-visible`).
- **Doppel-Escaping in Preis/m²** — Ortsnamen mit Sonderzeichen wurden doppelt escaped (`&amp;amp;`). `esc_html()` nur noch bei der Ausgabe, nicht innerhalb von `sprintf()`.
- **PDF-Expose Nonce** — `get_the_ID()` durch `get_queried_object_id()` ersetzt fuer zuverlaessige Nonce-Validierung.
- **localStorage Safari** — `setItem()`/`getItem()` in try/catch gewrapped (crashed in Safari Private Browsing).
- **PLZ 11xxx Berlin** — Fehlende PLZ-Zuordnung im Finanzrechner ergaenzt (Grunderwerbsteuer war 5.0% statt 6.0%).
- **Uninstall Cleanup** — 11 fehlende Customizer-Settings, License-Options und Import-Transient in `uninstall.php` ergaenzt.

---

## [1.16.0] — 2026-06-09

### Hinzugefuegt
- **CC-Adresse fuer Kontaktanfragen** — Neues Feld "CC-Adresse (optional)" unter Darstellung → Kontaktanfragen in den Plugin-Einstellungen. Jede Kontaktanfrage wird zusaetzlich als Kopie an diese Adresse gesendet (z.B. info@maklerfirma.de). Die primaere Mail geht weiterhin an die Kontaktperson der Immobilie (oder den WP-Admin als Fallback).

---

## [1.15.6] — 2026-06-09

### Behoben
- **Listenansicht: Meta-Grid** — Meta-Informationen (Wohnflaeche, Zimmer, Schlafzimmer) wurden in der Listenansicht abgeschnitten. Statt 4 Spalten in einer Reihe zu quetschen jetzt konsistentes 2x2-Grid wie in der Kachelansicht.

---

## [1.15.4] — 2026-06-09

### Geaendert
- **MPA View Transition entfernt** — Cross-Document View Transition (Archiv → Detail) verursachte sichtbares Flackern beim Seitenwechsel und wurde entfernt. Die same-page View Transition beim Grid/List-Wechsel bleibt erhalten.
- **Zurueck-Button** nutzt jetzt `history.back()` statt hartem Archiv-Link — navigiert zur tatsaechlichen Herkunftsseite (Homepage, Grid-Block, Archiv Seite 2 etc.). Archiv-Link bleibt als Fallback fuer Direktzugriffe.

---

## [1.15.2] — 2026-06-09

### Hinzugefuegt
- **View Transition beim Grid/List-Wechsel** — Sanfter Crossfade (0.25s) via View Transition API beim Umschalten zwischen Kachel- und Listenansicht. Fallback fuer aeltere Browser. `prefers-reduced-motion` wird respektiert.

### Behoben
- **Leaflet 404 auf dem Server** — `.gitignore` hatte `vendor/` ohne fuehrenden Slash, was auch `assets/vendor/leaflet/` ausschloss. Leaflet JS/CSS und Marker-Images waren nicht im Repo → 404 → `L is not defined`. Fix: `/vendor/` (nur Root) + Vendor-Dateien getrackt.

---

## [1.15.1] — 2026-06-09

### Hinzugefuegt
- **CTA-Button im Immo Grid** — Neuer optionaler "Zu allen Immobilien"-Button unter dem Grid. Im Gutenberg-Block ueber Sidebar-Panel "CTA-Button" aktivierbar mit anpassbarem Text und URL (Default: Immobilien-Archiv). Im Shortcode: `[dbw_immo_grid cta="yes" cta_text="Alle Objekte" cta_url="/immobilien/"]`.

### Behoben
- **Pagination im Grid-Block** — Pagination nutzte `paginate_links()` ohne Wrapper-Markup, sodass die gestylten `.dbw-page-item` CSS-Selektoren nicht griffen. Jetzt identische Markup-Struktur wie im Archiv (Liste mit `<li class="dbw-page-item">`).

---

## [1.15.0] — 2026-06-09

### Hinzugefuegt
- **Karten-Consent Toggle** — Neuer Customizer-Schalter "Karten-Consent anzeigen (fuer Cookie-Tools wie Borlabs)". Standardmaessig **deaktiviert**: Karte wird direkt geladen ohne Consent-Placeholder. Aktivieren fuer Instanzen mit Borlabs Cookie o.ae., damit der bisherige "Karte laden"-Placeholder mit Borlabs-Integration erscheint.

### Behoben
- **Karte laedt nicht ohne Cookie-Tool** — Auf sauberen WP-Instanzen ohne Borlabs wurde die Karte nie sichtbar, da der Consent-Placeholder immer angezeigt wurde, aber kein Cookie-Tool den Consent-Flow ausloeste. Jetzt wird die Karte standardmaessig direkt geladen.
- **Infra-Score Hover-Effekt** — Dunkler Hintergrund beim Hover/Focus auf Kategorie-Balken (Einkaufen, Bildung, Verkehr) entfernt. Theme-Styles ueberschrieben den Button-Style — jetzt explizit zurueckgesetzt.
- **WhatsApp-Button unterstrichen** — Text-Unterstreichung im Sidebar-CTA entfernt. `text-decoration: none` im Base-Style `.dbw-cta` ergaenzt, damit alle CTA-Buttons konsistent sind (egal ob `<a>` oder `<button>`).

---

## [1.14.4] — 2026-06-05

### Behoben
- **503-Crash beim Speichern der Einstellungen** — Endlosrekursion im `sanitize()`-Callback behoben. `PageGenerator::create_reference_page()` rief `update_option()` auf dieselbe Option auf, was `sanitize()` erneut triggerte und eine Endlosschleife ausloeste, die PHP-FPM zum Absturz brachte.
- **XML-Import auf PHP 8.2** — `libxml_disable_entity_loader(true)` blockierte auf PHP 8.2 das Laden lokaler XML-Dateien komplett ("failed to load external entity"). Aufruf wird auf PHP 8.0+ uebersprungen (dort standardmaessig deaktiviert).
- **ZIP mit Unterordnern** — AJAX-Import suchte XMLs nur im Root des entpackten Verzeichnisses. ZIPs mit Unterordner-Struktur (z.B. immonex Demo-Daten) wurden nicht verarbeitet. Jetzt rekursive Suche wie im Cron-Import.
- **PHP 8.2 Warnungen** — `Undefined array key "anrede"` und `Automatic conversion of false to array` in PageGenerator behoben.

---

## [1.14.0] — 2026-06-05

### Hinzugefuegt
- **Lizenz-System** — 30 vorgenierte Lizenzschluessel (SHA256-gehasht im Code, Klartext-Keys in `LICENSE-KEYS.txt`). Ohne gueltige Lizenz wird nur der Admin-Bereich geladen (Settings + Lizenz-Tab). Frontend, Import und Bloecke sind ohne Key deaktiviert.
- **Lizenz-Tab** in den Plugin-Einstellungen mit Aktivierungsformular und Status-Anzeige.
- **GitHub Auto-Updater** — Plugin-Updates direkt ueber das WordPress-Dashboard via GitHub (plugin-update-checker v5.7). Kein wordpress.org noetig.
- **Media Cleanup** — Beim endgueltigen Loeschen einer Immobilie werden alle zugehoerigen Mediathek-Eintraege automatisch mit entfernt. Bilder bleiben erhalten solange der Post im Papierkorb liegt.

---

## [1.13.0] — 2026-06-03

Umfassendes Audit-Hardening: Sicherheit, Accessibility, SEO und Performance.

### Sicherheit
- **Escaping Best Practices** — `esc_html()` auf Preis-Labels in ContactModal (Sticky-Bar + Quickfacts), HTML-Entities durch UTF-8-Zeichen ersetzt. `esc_attr()`/`esc_html()` in Settings-Callbacks (`checkbox_callback`, `text_callback`).
- **Inline-JS entfernt** — `onmouseover`/`onmouseout` auf Lightbox-Buttons durch CSS `:hover`/`:focus-visible` ersetzt.

### Accessibility
- **WCAG AA Kontrast** — Meta-Label-Farbe von `#95a5a6` (2.8:1) auf `#767676` (4.5:1) angehoben (7 Stellen).
- **Lightbox alt-Text** — Bildbeschreibungen aus Gallery-Daten werden jetzt an die Lightbox durchgereicht und als `alt`-Attribut gesetzt.
- **ARIA-Attribute** — `aria-label`, `aria-expanded`, `aria-controls` auf Filter-Toggle. `aria-label`, `aria-pressed` auf View-Switcher (Grid/Liste). Agent-Bild in Success-View hat jetzt `alt="Name"`.
- **Lightbox Focus-Visible** — Buttons haben jetzt sichtbaren Fokus-Ring per CSS statt JS-Hover.

### SEO
- **Archiv-OG-Tags** — `og:url`, `og:image` (Fallback: Site-Icon/Logo) und `og:site_name` auf Archiv- und Taxonomie-Seiten.
- **og:type** — Single-Seiten nutzen jetzt `article` statt `website`.
- **Title-Filter** — `document_title_parts` greift jetzt auch fuer Archiv- und Taxonomie-Seiten.
- **JSON-LD @id** — `@id` mit `#listing`-Fragment fuer Entity-Deduplizierung im Schema.

### DSGVO
- **Privacy-API** — `wp_privacy_personal_data_exporter`/`_eraser` Stub-Hooks registriert (neue `Privacy.php`). Plugin speichert kein PII, aber die Hooks signalisieren DSGVO-Konformitaet.

### Performance
- **Admin-JS Scope** — `admin.js` wird nur noch auf Plugin-eigenen Seiten geladen (Import, Settings, Property-Edit) statt auf allen Admin-Seiten.
- **Redundanter Meta-Call** — Doppelter `get_post_meta()` fuer Energieklasse im Single-Template entfernt.
- **Kontaktperson-Bild** — `width`/`height`-Attribute und `loading="lazy"` ergaenzt.

### Code Quality
- **Status-Labels i18n** — Fallback-Strings `Referenz`, `Verkauft`, `Reserviert` in `__()` gewrapped.

---

## [1.12.2] — 2026-06-03

Customizer-Erweiterungen und Kleinigkeiten.

### Hinzugefuegt
- **Customizer: Abstand nach oben** — separater Regler fuer Archiv (Default: 6rem) und Detailseite (Default: 2rem) unter "Archiv & Suche" bzw. "Detailansicht". Erlaubt individuelle Anpassung an Theme-Header-Hoehe.

### Geaendert
- **Archiv-Template** — Hardcodiertes `padding: 6rem 0rem` entfernt, wird jetzt vom Customizer gesteuert.
- **frontend.css** — Hardcodiertes `padding-top: 6rem` auf `#dbw-immo-suite` entfernt.

### Behoben
- **Doppelte Telefonnummer** — Redundanter Telefon-Link unterhalb der CTA-Buttons (WhatsApp/Anfragen) in der Sidebar entfernt. Nummer bleibt nur beim Ansprechpartner.
- **Karten-Platzhalter** — Pin-Icon und Text vertikal+horizontal zentriert (flexbox).

---

## [1.12.1] — 2026-06-03

DSGVO-Konformitaet und kritische Bugfixes aus dem Audit.

### DSGVO / Datenschutz
- **Leaflet lokal gebuendelt** — CSS, JS und Marker-Images in `assets/vendor/leaflet/` statt vom externen CDN (unpkg.com). Keine IP-Uebertragung an Dritte mehr beim Laden der Library.
- **Karten-Consent-Platzhalter** — OpenStreetMap-Karte laedt nicht mehr automatisch. Stattdessen "Karte laden"-Platzhalter mit Hinweis "Dabei werden Daten an OpenStreetMap uebertragen." Karte wird erst nach explizitem Klick initialisiert.
- **Borlabs Cookie Integration** — `data-borlabs-cookie-type` und `data-borlabs-cookie-id="openstreetmap"` Attribute auf dem Platzhalter. Automatische Karten-Initialisierung wenn Consent bereits ueber Borlabs erteilt wurde. Event-Listener fuer nachtraegliche Einwilligung (`borlabs-cookie-consent-saved`).

### Behoben
- **Privacy-Link im Kontakt-Modal** — `esc_html__()` escaped die `<a>`-Tags des Datenschutz-Links weg, sodass der Link nicht klickbar war. Gefixt: `__()` mit separatem `esc_url()` auf dem href-Attribut.
- **Undefinierte Variable `$xml_path_raw`** — PHP Notice im Importer-Log behoben (Variable wurde nach Refactoring auf `resolve_import_path()` nicht entfernt).
- **ABSPATH-Guard** in `Settings.php` ergaenzt (einzige Datei die ihn noch nicht hatte).

---

## [1.12.0] — 2026-06-03

Zwei neue Features: WhatsApp-Kontakt-Button als zusaetzlicher Kommunikationskanal und Preis-pro-Quadratmeter-Vergleich mit Durchschnittswerten pro Standort.

### Hinzugefuegt
- **WhatsApp-Kontakt-Button** — vollstaendige Integration an 4 Stellen:
  - **Sidebar CTA-Stack** — gruener Button (#25D366) zwischen "Immobilie anfragen" und Telefon-Link, offizielles WhatsApp-SVG-Icon
  - **Floating-Button** — 56x56px Kreis (fixed bottom-right), Puls-Animation, verschwindet bei offenem Modal (`body:has(dialog[open])`), Mobile-Position ueber Sticky-Bar
  - **Mobile Sticky-CTA-Bar** — WhatsApp-Icon-Button neben "Anfragen"
  - **Modal Success-Screen** — "Oder direkt per WhatsApp schreiben"-Link mit Icon
- **WhatsApp-URL-Generierung** — `https://wa.me/{nummer}?text={nachricht}` mit `rawurlencode()`, Nummer-Normalisierung (nur Ziffern, kein +)
- **Vorbefuellte Nachricht** — Platzhalter `{ansprechpartner}`, `{titel}`, `{url}`, `{name}`, beruecksichtigt Du/Sie-System via `dbw_anrede()`
- **Nummer-Logik** — Prioritaet: globale Override-Nummer → Kontaktperson des Objekts → Button wird ausgeblendet
- **Neue Datei `WhatsAppButton.php`** (`src/Frontend/`) — zentrale Klasse mit `get_whatsapp_url()`, `render_cta_button()`, `render_floating_button()`, `render_success_link()`
- **Backend-Einstellungen** (Tab "Darstellung", Sektion "WhatsApp"):
  - `whatsapp_enabled` — WhatsApp-Button global aktivieren (Checkbox)
  - `whatsapp_floating` — Floating-Button anzeigen (Checkbox)
  - `whatsapp_number_override` — globale WhatsApp-Business-Nummer (Tel-Input, ueberschreibt Kontaktperson)
  - `whatsapp_cta_text` — Button-Beschriftung (Text, Default: "Per WhatsApp anfragen")
  - `whatsapp_message_template` — Nachrichtenvorlage mit Platzhaltern (Textarea)
- **Customizer-Toggles** — `dbw_immo_single_show_whatsapp` (Default: an), `dbw_immo_whatsapp_floating` (Default: aus)
- **Preis-pro-Quadratmeter-Vergleich** — automatische Berechnung und Vergleich mit Standort-Durchschnitt:
  - **Neue Datei `PriceComparison.php`** (`src/Frontend/`) — Berechnung, Transient-Caching, Rendering
  - Abweichungs-Indikator (ueber/unter/im Durchschnitt) mit Badge
  - Optional auf Archiv-Karten als Badge
  - Backend-Einstellungen: Show/Hide-Toggles, Min. Vergleichsobjekte, Cache-Dauer
  - Customizer-Toggles fuer Einzelansicht und Archiv

### Geaendert
- **ContactModal.php** — WhatsApp-Integration an 3 Stellen (CTA-Stack, Success-Screen, Sticky-Bar)
- **Plugin.php** — `WhatsAppButton` und `PriceComparison` im Loader registriert
- **Customizer.php** — 4 neue Toggles (WhatsApp anzeigen, WhatsApp Floating, Preis/m² Single, Preis/m² Archiv)
- **Settings.php** — 2 neue Sektionen "WhatsApp" und "Preis pro m²" mit Sanitization
- **frontend.css** — ~100 Zeilen neue Styles (WhatsApp-Button, Floating, Pulse-Animation, Print-Hide, Success-Link)
- **Version** auf 1.12.0 aktualisiert

### Technische Details
- Kein JavaScript noetig — reine `<a href>` Links (Desktop: WhatsApp Web/App, Mobile: WhatsApp App)
- `rel="noopener"` und `aria-label` auf allen externen Links
- Eigene CSS-Klassen fuer Event-Tracking (Google Analytics etc.)
- Floating-Button wird bei `dialog[open]` via CSS `:has()` ausgeblendet (kein JS)
- `@media (prefers-reduced-motion)` deaktiviert Pulse-Animation
- Transient-basierter Cache fuer Preis/m²-Durchschnittswerte

---

## [1.11.0] — 2026-06-03

Zwei neue Analyse-Features: Visueller Infrastruktur-Score und Energiekosten-Rechner auf der Detailseite.

### Hinzugefuegt
- **Infrastruktur-Score** — visueller Score (0–10) basierend auf `distanz_*` Meta-Feldern, aehnlich Walk Score
  - SVG-Ring-Animation mit Score-Zahl, Farbe (Gruen 8+, Blau 6-7.9, Orange 4-5.9, Rot 0-3.9)
  - 5 gewichtete Kategorien: OEPNV (25%), Einkaufen (20%), Bildung (25%), Gastronomie (10%), Verkehr (20%)
  - Horizontale Fortschrittsbalken mit SVG-Icons und aufklappbaren Distanz-Details
  - Gewichtungs-Umverteilung bei fehlenden Kategorien, Mindest-Datenbasis (3 Felder)
  - Expose-Integration (Seite 3 Lage)
- **Neue Datei `InfrastructureScore.php`** (`src/Frontend/`)
- **Neue Datei `infra-score.js`** (`assets/js/`) — Ring- und Balken-Animation via IntersectionObserver
- **Energiekosten-Rechner** — geschaetzte monatliche/jaehrliche Heizkosten inline im Energieausweis-Bereich:
  - Berechnung: Endenergieverbrauch × Wohnflaeche × Preis/kWh
  - Interaktiver Energiepreis-Slider pro kWh
  - Automatische Erkennung des Energietraegers (9 Typen: Gas, Oel, Strom, Fernwaerme, Holz, Pellet, Waermepumpe, Fluessiggas, Solar)
  - 9 konfigurierbare Energiepreise in den Einstellungen (Tab "Rechner")
  - Aktivierbar per Setting `energy_show_costs`

### Geaendert
- **single-immobilie.php** — alte Distanz-Liste ersetzt durch `InfrastructureScore::render()`
- **expose.php** — `InfrastructureScore::render_expose()` auf Seite 3
- **EnergyRenderer.php** — Energiekosten-Rechner integriert
- **Plugin.php** — `InfrastructureScore` im Loader registriert
- **Customizer.php** — Toggle "Infrastruktur-Score anzeigen"
- **Settings.php** — Sektion "Energiekosten-Schaetzung" im Tab "Rechner" mit 9 Energiepreisfeldern + Toggle
- **frontend.css** — ~150 Zeilen neue Styles (Ring, Balken, Kategorien, Details, Energiekosten)

---

## [1.10.0] — 2026-06-02

Professionelle Expose-Ansicht ersetzt den bisherigen Drucken-Button. Standalone-Seite ohne Theme-Header/Footer, optimiert fuer A4-Druck und PDF-Export.

### Hinzugefuegt
- **Expose-Seite** (`?expose=1`) — standalone HTML-Seite ohne Theme, optimiert fuer A4-Druck/PDF-Export via Browser-Dialog "Als PDF speichern"
- **Neue Datei `PdfExpose.php`** (`src/Frontend/`) — Controller-Klasse mit `template_redirect`-Hook, Nonce-Schutz, Datensammlung aus allen Meta-Feldern
- **Neue Datei `expose.php`** (`templates/`) — 5-seitiges Expose-Template:
  - Seite 1 (Cover): Hero-Bild volle Breite, Objektart-Badge, Titel, Adresse, Key Facts Strip (Wohnflaeche, Zimmer, Grundstueck, Baujahr, Preis), Makler-Branding Footer
  - Seite 2 (Details): Zweispaltiges Layout mit Beschreibung + Ausstattung (Features als Badges) links, Eckdaten-Tabelle (alle Flaechen + Preise) rechts
  - Seite 3 (Lage & Energie): Lagebeschreibung, Entfernungen-Tabelle, Energiedaten mit farbiger A+–H Skala
  - Seite 4 (Bilder): 2-spaltiges Bildergrid (bis zu 6 Bilder) + Grundrisse
  - Letzte Seite (Kontakt): Ansprechpartner-Card mit Foto, Firmendaten aus Makler-SEO-Einstellungen, rechtlicher Disclaimer
- **Auto-Print-Dialog** — Print-Dialog oeffnet sich automatisch nach Seitenladen (600ms Delay fuer Bildladen)
- **Screen-Vorschau** — Info-Bar mit manuellem "PDF speichern / Drucken"-Button
- **Nonce-geschuetzte URLs** — Bot-Schutz fuer Expose-Links via `wp_nonce_url()`
- **`noindex, nofollow`** auf Expose-Seiten gegen Duplicate Content
- **Du/Sie System** — Ansprechpartner-Ueberschrift und Info-Bar nutzen `dbw_anrede()`
- **Customizer-Farben** — Accent und Primary aus Customizer-Settings uebernommen
- **`print-color-adjust: exact`** fuer korrekte Energieskala-Farben im Druck
- **`@page :first`** mit randlosen Margins fuer Cover-Hero-Bild

### Geaendert
- **single-immobilie.php** — Drucken-Button (`<button onclick="window.print()">`) ersetzt durch Expose-Link (`<a target="_blank">`), neues Download-SVG-Icon statt Drucker-Icon
- **Customizer.php** — Toggle-Label von "Drucken-Button im Slider anzeigen" auf "Expose/PDF-Button im Slider anzeigen"
- **Plugin.php** — `PdfExpose` im Loader registriert
- **Version** auf 1.10.0 aktualisiert

### Technische Details
- Null externe Abhaengigkeiten (kein mPDF, kein Composer, kein JavaScript-Build)
- Standalone-HTML mit eingebettetem CSS, `@page`-Regeln fuer A4-Seitenumbrueche
- Wiederverwendet bestehende Helper-Funktionen (`dbw_format_number()`, `dbw_format_phone()`, `dbw_anrede()`)
- Org-Daten aus `dbw_immo_suite_settings` (Makler-SEO Tab)
- Bilder via `wp_get_attachment_image_url($id, 'large')` fuer Druckqualitaet
- `update_meta_cache()` vor Gallery-Loop gegen N+1

---

## [1.9.0] — 2026-06-02

Neuer interaktiver Kaufnebenkosten- & Finanzierungsrechner auf der Detailseite fuer Kaufobjekte.

### Hinzugefuegt
- **Kaufnebenkosten-Rechner** — automatische Aufschluesselung: Kaufpreis, Grunderwerbsteuer (PLZ-basiert nach Bundesland), Notarkosten, Grundbuchamt, Maklerprovision, Gesamtkosten
- **Finanzierungsrechner** — 3 interaktive Slider (Eigenkapital, Zinssatz, Tilgung) mit Live-Berechnung von Darlehenssumme, monatlicher Rate und Zinskosten nach 10 Jahren (monatsgenaue Amortisation)
- **PLZ-zu-Bundesland-Mapping** — alle 16 Bundeslaender mit korrekten Grunderwerbsteuersaetzen (3,5%–6,5%)
- **Backend-Settings** — 5 neue Felder im Tab "Darstellung" unter "Finanzierungsrechner": Notarkosten %, Grundbuchamt %, Default-Zinssatz, Default-Tilgung, Grunderwerbsteuer Override
- **Customizer-Toggle** — `dbw_immo_single_show_calculator` (Standard: an)
- **Neue Datei `FinanceCalculator.php`** (`src/Frontend/`) — PHP-Klasse mit `init()` und statischem `render()`
- **Neue Datei `finance-calculator.js`** (`assets/js/`) — Vanilla JS, kein jQuery
- **Zwei-Spalten Card-Layout** — Kaufnebenkosten-Card links, Finanzierung-Card rechts mit Icon-Headern und Accent-Unterstreichung
- **Provision-Anzeige** — exakter Prozentwert aus Meta-Feld (z.B. "3,57 %") statt gerundeter Wert
- **Du/Sie System** — alle User-facing Strings nutzen `dbw_anrede()` via `wp_localize_script()`
- **Print** — Rechner wird beim Drucken ausgeblendet
- **Reduced Motion** — Slider-Animationen deaktiviert bei `prefers-reduced-motion`
- **Responsive** — Cards stapeln ab 900px, optimiertes Mobile-Layout ab 600px

### Geaendert
- **Plugin.php** — `FinanceCalculator` im Loader registriert
- **Customizer.php** — Toggle fuer Finanzierungsrechner hinzugefuegt
- **Settings.php** — Sektion "Finanzierungsrechner" mit 5 Number-Feldern, Sanitization mit min/max Clamp
- **single-immobilie.php** — Render-Aufruf zwischen Lage und Energie eingefuegt
- **frontend.css** — ~180 Zeilen neue Styles (Cards, Rows, Sliders, Result-Box, Print-Hide)
- **Version** auf 1.9.0 aktualisiert

---

## [1.8.0] — 2026-06-02

Umfassendes Security-Hardening, Performance-Optimierung, Accessibility-Verbesserungen und UI/UX-Modernisierung. Ergebnis eines 3-Runden-Audits.

### Sicherheit
- **XXE-Schutz** — Neue `safe_load_xml()` Methode mit `LIBXML_NONET` und `libxml_disable_entity_loader()` fuer alle XML-Parsing-Stellen
- **Path Traversal** — `realpath()` Validierung in `upload_image()`, `ajax_process_batch()` und `ajax_validate_path()`
- **Upload-Whitelist** — Nur jpg/jpeg/png/gif/webp/pdf erlaubt (kein SVG wegen Stored XSS)
- **Email Header Injection** — Newlines werden aus `$name` im Reply-To Header entfernt
- **XSS im Admin** — Debug-Tab in PropertyDetails nutzt `esc_html()` statt `print_r()`
- **Admin XSS** — `showError()` in admin.js nutzt `.text()` statt `.html()` fuer Fehlermeldungen
- **Nonce-Fix** — JS und PHP verwenden konsistent `dbw_immo_validate_path` als Nonce-Action
- **SQL Injection** — `$wpdb->prepare()` in uninstall.php LIKE-Query und Filter.php meta_key Joins
- **Rate Limiting** — 2-Minuten-Cooldown pro Email+IP auf Kontaktformular
- **Post-Validierung** — ContactForm prueft ob Property existiert und korrekten Post-Type hat
- **ABSPATH Guards** — Alle 25 PHP-Dateien in src/ (nach namespace-Deklaration)
- **Log-Schutz** — Import-Log in `plugin/logs/` mit `.htaccess` Deny-All statt oeffentlichem wp-content
- **Sichere Temp-Files** — `wp_tempnam()` mit Cleanup bei Fehler statt `sys_get_temp_dir()`
- **Error Leaking** — Exception-Messages gehen ins Log statt an den User
- **Path Traversal Settings** — Custom Import-Pfad wird per `realpath()` gegen ABSPATH geprueft
- **Pfad-Konsolidierung** — Duplizierte Pfad-Aufloesung in `resolve_import_path()` zusammengefuehrt

### Performance
- **DB-Queries** — `get_post_custom()` statt 42 einzelner `get_post_meta()` Calls auf Single-Page (~100 → ~20 Queries)
- **CardRenderer** — `get_post_custom()` statt 8 einzelner Calls (×12 Karten = ~84 Queries gespart pro Archiv)
- **Attachment Meta Cache** — `update_meta_cache()` vor Gallery-Loop verhindert N+1
- **Importer Queries** — Direkte `$wpdb->prepare()` statt `WP_Query` fuer openimmo_id und Attachment-Lookups
- **Garbage Collection** — `array_flip()` statt `in_array()` fuer O(1) statt O(N) Lookups
- **Responsive Images** — `srcset`, `sizes`, `width`/`height` Attribute auf allen Bildern
- **Lazy Loading** — `loading="lazy"` + `decoding="async"` auf Galerie- und Kartenbildern
- **Fetch Priority** — Erstes Galerie-Bild mit `fetchpriority="high"` fuer LCP
- **Thumbnails** — `wp_get_attachment_image()` mit `thumbnail` Size statt `large` fuer 80px Thumbs
- **Similar Properties** — `orderby date DESC` statt `orderby rand` (kein Full Table Scan mehr)
- **Leaflet** — `wp_enqueue_style/script` statt inline `<link>`/`<script>` Tags
- **Memory** — `wp_raise_memory_limit('admin')` statt `@ini_set('memory_limit', '2048M')`

### Accessibility
- **Keyboard Navigation** — Gallery-Slides und Grundrisse sind jetzt `<button>` statt `<div onclick>`
- **Focus Trap** — Lightbox haelt Tab-Focus innerhalb des Overlays
- **Focus Return** — Lightbox gibt Focus zurueck an Trigger-Element beim Schliessen
- **Focus Visible** — Globale `:focus-visible` Styles fuer alle interaktiven Elemente
- **aria-labels** — Zurueck-Link, Teilen-Button, Drucken-Button, Gallery-Thumbs, Lightbox-Buttons
- **Farbkontraste** — `--dbw-accent` auf #2573a7 (4.6:1), `--dbw-gray` auf #5f6b6d (5.0:1) fuer WCAG AA
- **prefers-reduced-motion** — Alle Animationen deaktiviert (Cards, Sections, Modal, Filter, Lightbox, Intents)

### UI/UX
- **Multi-Step Contact Modal** — Typeform-Style mit 2 Steps: Intent-Auswahl (4 animierte SVG-Cards) → Kontaktdaten
- **Progress Bar** — Visueller Fortschritt (50%/100%) im Modal-Header
- **SVG Icons** — Emoji-Icons durch konsistente SVG Line-Icons ersetzt (Modal + CTA-Button)
- **Entrance Animations** — Staggered Card-Reveal beim Scrollen (80ms Versatz, IntersectionObserver)
- **Section Fade-Up** — Sektionen auf Single-Page faden beim Scrollen ein
- **Shimmer Loading** — Skeleton-Effekt auf Kartenbildern waehrend Laden
- **Smooth Filter Toggle** — CSS max-height Transition statt hartes display:none
- **Card Image Zoom** — Hover-Zoom-Effekt auf Kartenbildern (CSS transform)
- **Grayscale Fix** — `$use_grayscale` statt undefiniertem `$is_inactive` im CardRenderer
- **CSS Variables** — `--dbw-border`, `--dbw-border-light`, `--dbw-bg-muted`, `--dbw-shadow-hover` eingefuehrt
- **Hardcoded Farben** — 15+ Stellen durch CSS Custom Properties ersetzt

### SEO
- **Schema Agent** — `agent` Property auf RealEstateListing (Kontaktperson oder Org-Fallback)
- **Schema dateModified** — Aenderungsdatum im JSON-LD
- **Schema priceSpecification** — `UnitPriceSpecification` mit `MONTH` fuer Mietobjekte
- **robots noindex** — Verkaufte/Referenz-Objekte werden nicht indexiert
- **Sitemap-Filter** — Verkaufte/Referenz-Objekte aus WordPress-Sitemap ausgeschlossen
- **SEO Title** — `document_title_parts` Filter mit Objektart + Stadt
- **Archive Meta** — description, OG und Twitter Cards auf Archiv-/Taxonomieseiten
- **og:image Dimensionen** — width/height auf Single-Seiten
- **og:locale** — `de_DE` auf allen Seiten
- **twitter:card Fallback** — `summary` wenn kein Bild vorhanden

### Code Quality
- **Lightbox extrahiert** — 79 Zeilen Inline-JS in `assets/js/lightbox.js` (cachebar, CSP-kompatibel)
- **Inline CSS extrahiert** — Gallery-Button und Similar-Properties Styles in frontend.css
- **Similar Properties** — Nutzt CardRenderer::render() statt 150 Zeilen Inline-HTML
- **Template reduziert** — single-immobilie.php um ~200 Zeilen gekuerzt
- **Beschreibungstexte** — `wp_kses_post()` statt `esc_html()` (erhalt HTML-Formatierung aus OpenImmo)
- **Version** — Synchronisiert auf 1.8.0 (Plugin-Header, Konstante, package.json)
- **@-Operator** — `set_time_limit()` mit `function_exists()` Guard statt `@set_time_limit()`
- **require_once** — Guard mit `function_exists('media_handle_sideload')` statt Mehrfach-Include
- **Sticky Sidebar** — `overflow: hidden` → `overflow: visible` auf Container (war der Grund warum Sticky nie funktionierte)

### Dokumentation
- **docs/AUDIT-PROMPT.md** — Wiederverwendbarer Audit-Prompt
- **docs/TODO.md** — Bekannte Altlasten und Feature-Roadmap
- **docs/PROMPT-KAUFNEBENKOSTEN.md** — Feature-Prompt fuer Finanzierungsrechner
- **docs/PROMPT-PDF-EXPOSE.md** — Feature-Prompt fuer PDF-Expose-Generator

---

## [1.7.0] — 2026-05-28

Kontaktformular komplett neu: Single-Step-Modal mit Intent-basierter Lead-Qualifizierung ersetzt das alte Inline-Formular.

### Hinzugefuegt
- **Neue Datei `ContactModal.php`** — natives `<dialog>`-Modal mit CTA-Buttons in der Sidebar, Quick-Facts im Header, Intent-Radio-Pills, kontextuelle Zusatzfelder je nach Intent, Datenschutz-Checkbox, Honeypot-Spamschutz, animierter Erfolgs-Screen mit Makler-Kontaktkarte und "Was passiert jetzt?"-Block
- **Neue Datei `contact-modal.js`** — Modal-Steuerung (Open/Close/Backdrop), Intent-basierte Feld-Enthuellung, AJAX-Submit mit personalisierter Erfolgsanzeige, Mobile-Sticky-CTA-Bar mit IntersectionObserver
- **Mobile Sticky-CTA-Bar** — zeigt Preis + "Anfragen"-Button wenn Sidebar aus dem Viewport scrollt
- **Datenschutz-Checkbox** mit automatischem Link zur WordPress-Datenschutzseite (required)
- **Privacy-Check** im AJAX-Handler (`ContactForm.php`)

### Geaendert
- **ContactForm.php** — AJAX-Handler erweitert um Intent-Felder (Besichtigung/Info/Preis/Rueckruf), strukturierte E-Mails mit Intent-Prefix im Betreff, Honeypot-Erkennung
- **single-immobilie.php** — Inline-Kontaktformular ersetzt durch `ContactModal::render_cta_buttons()`
- **Plugin.php** — `ContactModal` registriert, `contact-modal.js` mit `wp_localize_script` eingebunden
- **frontend.css** — ~500 Zeilen neue Modal-Styles (Dialog, Intent-Pills mit `:has()`, Context-Fields, Privacy, Success-Animation, Bottom-Sheet, Sticky-Bar)

### Entfernt
- Altes Inline-Kontaktformular (4-Feld-Form mit Inline-Script in der Sidebar)
- Multi-Step-Logik (Progress-Bar, Step-Navigation, localStorage-Persist, Property-Hook-Karte) — zugunsten des einfacheren Single-Step-Ansatzes

---

## [1.6.0] — 2026-05-28

Globale Du/Sie-Anrede: Plugin-Betreiber koennen zwischen foermlicher ("Sie") und persoenlicher ("Du") Ansprache umschalten.

### Hinzugefuegt
- **Du/Sie-Toggle** in den Plugin-Einstellungen (Sektion "Darstellung") mit Radio-Buttons und Live-Vorschau
- **Neue Helper-Klasse `Anrede.php`** (`src/Core/Anrede.php`) mit Methoden: `pick()`, `mode()`, `ihre()`, `ihnen()`, `sie_pronoun()`
- **Globale Funktion `dbw_anrede($sie, $du)`** fuer einfache Nutzung in Templates und Erweiterungen
- **Admin-Notice** mit Cache-Hinweis nach Umschaltung der Anrede

### Geaendert
- **ContactModal.php** — 10 Strings auf `dbw_anrede()` umgestellt (Hook-Frage, Kontaktdaten-Labels, Erfolgsseite, Agent-Hint, Naechste-Schritte)
- **ContactForm.php** — E-Mail-Antwort-Texte (Erfolg/Fehler) auf `dbw_anrede()` umgestellt
- **single-immobilie.php** — "Ihr Ansprechpartner" und "Das koennte Sie auch interessieren" auf `dbw_anrede()` umgestellt
- **Plugin.php** — `wp_localize_script` um `i18n`-Array erweitert fuer JS-seitige Strings
- **contact-modal.js** — "Senden..." und "Netzwerkfehler" nutzen lokalisierte Strings aus `dbwContactModal.i18n`
- **Settings.php** — Sanitization fuer `anrede`-Feld (Whitelist: sie/du), Event-Handler fuer Admin-Notice
- **.pot-Datei** regeneriert mit allen neuen Du/Sie-String-Paaren

---

## [1.5.0] — 2026-05-28

SEO-Optimierung: Strukturierte Daten (Schema.org JSON-LD) fuer Google Rich Results, AI Overviews und Sprachassistenten.

### Hinzugefuegt
- **Schema.org RealEstateListing** auf jeder Detailseite als JSON-LD — Preis, Waehrung, Flaeche (MTK), Zimmer, Badezimmer, Schlafzimmer, Baujahr, Geo-Koordinaten, Adresse, Energieklasse, Ausstattungs-Features, Verfuegbarkeit (InStock/LimitedAvailability/SoldOut), Geschaeftsfunktion (Sell/LeaseOut)
- **Schema.org BreadcrumbList** auf Archiv- und Detailseiten (Start → Immobilien → Objekt)
- **Schema.org RealEstateAgent** sitewide — Firmenname, URL, Logo, Telefon, E-Mail, Adresse aus Plugin-Settings
- **Settings-Sektion "Maklerfirma (SEO)"** mit 8 Feldern (Firmenname, URL, Logo, Telefon, E-Mail, Strasse, PLZ, Stadt)
- **Canonical-Tag** auf gefilterten Archiv-Seiten (`/immobilien/?marketing=Miete` → `/immobilien/`) gegen Duplicate Content
- **Neue Datei `SchemaOutput.php`** — saubere Trennung von Meta-Tags (SeoMeta) und strukturierten Daten (SchemaOutput)

### Geaendert
- **Conditional Asset Loading** — CSS/JS werden nur noch auf Immobilien-Seiten geladen (CPT, Archiv, Taxonomie) oder on-demand wenn ein Block/Shortcode gerendert wird; nicht mehr sitewide
- **Block/Shortcode Render-Callbacks** enqueuen CSS/JS selbstaendig (GridBlock, ReferencesBlock, Shortcode)
- **enqueue_block_assets** laedt CSS nur noch im Editor, nicht mehr auf jeder Frontend-Seite

### Behoben
- HTML-Entity-Bug im RealEstateAgent-Schema — `&amp;` statt `&` im Firmennamen (get_bloginfo gibt HTML-encoded aus)

---

## [1.4.0] — 2026-05-28

Grosses Produktionsreife-Release mit Security-Fixes, neuen Features und umfassender Code-Konsolidierung.

### Sicherheit
- AJAX Nonce-Verifizierung fuer alle 4 Import-Endpoints (prepare, batch, finalize, run)
- Path-Traversal-Schutz in `ajax_finalize_import` — loose_files werden gegen den konfigurierten Import-Pfad validiert
- Nonce wird via `wp_localize_script` an admin.js uebergeben

### Hinzugefuegt
- **Geo-Landing-Pages**: Ort-Filter in beiden Gutenberg-Blocks (`dbw/immo-grid`, `dbw/immo-references`)
- **Neuer Shortcode `[dbw_immo_grid]`** mit Parametern: count, columns, marketing, type, location, highlights, hide_price, show_date
- **Erweiterter Shortcode `[dbw_immo_references]`** mit location, columns, status (kommasepariert)
- **Spalten-Steuerung** (1-4) in beiden Blocks und Shortcodes
- **OpenStreetMap-Karte** auf Detailseiten via Leaflet.js (kein API-Key noetig)
- **Kontaktformular** auf Detailseiten — AJAX-basiert mit wp_mail, Nonce-Schutz, Validierung
- **SEO Meta-Tags** — Open Graph (og:title, og:description, og:image) + Twitter Cards, automatisch aus Objektdaten generiert, kompatibel mit Yoast/RankMath
- **Ausstattungs-Features** — OpenImmo `<ausstattung>` Parser fuer Balkon, Terrasse, Keller, Garage, Aufzug, Pool, Kamin etc.
- **Ausstattungs-Tab** im Property-Editor mit editierbarer Komma-Liste und Badge-Vorschau
- **Ausstattungs-Badges** auf Detailseiten als Pill-Tags
- **Status-Dropdown** im Property-Editor (Aktiv/Reserviert/Verkauft/Referenz)
- **Status-Lock** — verhindert Ueberschreibung durch OpenImmo-Import
- **Reserviert-Status** — oranges Badge + Grayscale-Bild, wird aus Archiv gefiltert
- **PHP Extension Checks** — Admin-Warnung wenn ZipArchive oder simplexml fehlt
- **Aktivierungs-Hook** — flush_rewrite_rules beim Aktivieren
- **Deaktivierungs-Hook** — Cron-Cleanup beim Deaktivieren
- **Uninstall-Routine** (uninstall.php) — raumt Options, Transients, Cron, Theme Mods auf
- **Shortcode-Dokumentation** als Tabelle in den Plugin-Einstellungen
- **Lazy Loading** fuer Galerie-Bilder (erstes Bild eager, Rest lazy)
- **Alt-Text Fallback** — "Objekttitel — Bild N" fuer Bilder ohne Alt
- **.pot Datei** fuer Uebersetzungen (987 Strings)
- **.distignore** fuer sauberes ZIP-Packaging
- **Referenz-Seite Auto-Recovery** — wird automatisch neu erstellt wenn geloescht
- **Admin-Notice** wenn Referenz-Seite nicht erstellt werden kann
- **Editor-Support** im CPT fuer manuelle Beschreibungen

### Geaendert
- **CardRenderer.php** — zentrale Card-Komponente ersetzt 5 duplizierte Implementierungen (-475 Zeilen)
- **Preislabel** zeigt jetzt korrekt "Kaufpreis" oder "Kaltmiete" (war vorher immer "Kaufpreis")
- **Preissortierung** nutzt COALESCE(kaufpreis, kaltmiete) — mischt Kauf- und Mietobjekte korrekt
- **CPT-Slug** wird jetzt aus den Plugin-Einstellungen angewendet (war vorher hardcoded)
- **jQuery entfernt** — frontend.js komplett in Vanilla JS umgeschrieben
- **filter_sold_from_main** zeigt nur noch Status=aktiv (vorher konnten reservierte Objekte durchrutschen)
- **Filter-Dropdowns** nutzen sanitize_title() fuer case-insensitive Slug-Matching
- **Energietraeger** wird als "Fluessiggas" statt "FLUESSIGGAS" angezeigt
- **EnergyRenderer** komplett auf CSS-Klassen umgestellt (inline Styles entfernt)
- **Galerie-Slider**, Navigation, Thumbnails nutzen CSS-Klassen statt inline Styles
- **Sidebar** nutzt CSS-Klasse fuer Sticky-Verhalten
- **Infrastruktur-Entfernungen** nutzen CSS-Klassen und escaped Output
- **Print-Expose** komplett ueberarbeitet — blendet Karte, Formular, Aehnliche Objekte aus, limitiert auf 5 Bilder
- **Aehnliche Objekte** — 3-stufiger Fallback (Typ+Vermarktung → nur Typ → neueste 3), nutzt $id statt get_the_ID()
- **Block-Build-Artefakte** werden im Git mitgefuehrt (Plugin funktioniert ohne npm)
- **Version** auf 1.4.0 aktualisiert (Header, Konstante, package.json)

### Behoben
- Fatal Error: `new WP_Query()` ohne Namespace-Prefix in single-immobilie.php
- Doppelte Registrierung von `register_block_categories` in Plugin.php
- Dreifaches CSS-Enqueuing (Plugin.php x2 + TemplateLoader.php)
- Aehnliche Objekte leer weil get_the_ID() nach endwhile null zurueckgibt
- ReferencesBlock ignorierte hide_price_sold Plugin-Setting (war hardcoded true)
- Referenz-Seite konnte nicht wiederhergestellt werden wenn manuell geloescht
- Trashed Referenz-Seiten wurden nicht als geloescht erkannt

### Accessibility
- `aria-label` auf Galerie-Navigationspfeilen
- `aria-label` auf Lightbox Close/Prev/Next Buttons
- `role="dialog"` und `aria-modal="true"` auf Lightbox-Overlay
- Alt-Text Fallback fuer alle Galerie- und Thumbnail-Bilder

---

## [1.3.0] — 2026-04-02

### Hinzugefuegt
- Glassmorphism Floating Actions im Galerie-Slider (Zurueck, Teilen, Drucken, Grundrisse)
- Print-Expose Layout (`@media print`) — A4-Format ohne Web-Elemente
- Web Share API fuer natives Teilen (WhatsApp, AirDrop etc.)
- Highlights-Box auf Detailseiten mit Customizer-Farbsteuerung
- Erweitertes Energiepass-Rendering mit grafischer Pfeil-Skala
- Aehnliche Objekte am Fuss der Detailseite
- Native Lightbox mit Keyboard-Navigation und Touch-Swipe
- Import-Pfad Einstellungsseite mit Dropdown, AJAX-Validierung und Server-Info

### Geaendert
- Immobilien-Grid nutzt durchgehend Outline-SVGs statt gefuellter Icons

### Behoben
- Scroll/Sticky-Verhalten zwischen Agent-Card und Highlights
- printf durch echo ersetzt (PHP 8.x ArgumentCountError)
- ModSecurity WAF 503 durch key-basierte Pfad-Auswahl vermieden

---

## [1.2.0] — 2026-02-25

### Hinzugefuegt
- Gutenberg-Block `dbw/immo-references` fuer Referenzen und verkaufte Objekte
- Gutenberg-Block `dbw/immo-grid` zum Anzeigen und Filtern aktueller Immobilien
- Inspector Controls im Block-Editor (Taxonomie-Filter, Preis-Ausblendung, Layout)
- SEO-freundliche URL-Struktur fuer Referenz-Seiten (`/immobilien/referenzen/`)

### Behoben
- 301-Redirect verhindert Crawlen doppelter Root-Seiten
- Block-Pfad Korrektur fuer fehlerfreie Registrierung im Editor

### Kompatibilitaet
- Shortcode `[dbw_immo_references]` bleibt voll funktionsfaehig

---

## [1.1.0] — 2026-02-20

### Hinzugefuegt
- Referenz- und Verkauft-System via Shortcode
- Dynamische Status-Badges (Verkauft, Reserviert, Referenz)

---

## [1.0.0] — 2026-02-18

### Hinzugefuegt
- Erste stabile Version der DBW Immo Suite
- OpenImmo XML Importer mit Batch-Processing und Logging
- Responsive Grid & List View mit Umschalter
- Erweiterte Such- und Filterleiste (AJAX-ready)
- WordPress Customizer Integration fuer Styling und Layout
- Vollstaendige CSS Isolation (`#dbw-immo-suite`)
- Performance-Optimierungen fuer grosse Objektbestaende
