## 1. Gruppe (BA)
### Aktueller Stand:
* Repository erstellt
* Überführung in Jupyter Notebook ausprobiert
> * Wenig sinnvoll
> -> Skript bleibt als solches bestehen (Aufruf über command line)
* Erste grobe Auswertung der Daten liegt bereit
### Nächste Schritte:
* Code "zum Laufen bringen"
* "Deep Dive" der Daten
* Auswertung anhand Dienstgrad

## Gruppe 3
### Aktueller Stand:
* Filter
> * interne Links, Dateipfade, Duplikate
* Outlinks erreichbar/nicht erreichbar

* Kategorisiert: (ca. 29%)
> * Wissenschaftlich
> * Social Media
> * Journals
> * DOIs
> * PDFs
> * Externe Hochschulen

* Nicht kategorisiert: private Webseiten etc.
* Verteilung pro Kategorie analysiert
* Anzahl Links pro Personenseite analysiert

Rechtlich: 
* Scraping für wissenschaftliche Arbeiten grundsätzlich erlaubt
*Vorgaben der Webseiten
> * AGBs
> * robots.txt

LinkedIn
* Scraper kann auf Whitelist gesetzt werden
> * Beschreibung des Projekte etc. erforderlich

## Interne Links
* Scrapy angeschaut um die TH Seiten zu 
* Problem: nur Startseiten definierbar
* nicht alle Personenseiten fangen gleich an
* dauert recht lange, ca. 27 minuten, Daten mehrere GB groß, nur eine Tiefe von 3
* es werden Ordner entsprechend der Pfade erstellt
* bei einer Tiefe von 3 werden Personen gescrapet, aber nicht die Seiten
* evtl. externen Server, da Daten bei höherer Tiefe stark ansteigen
* evtl. Namen tokenizen, damit der Abgleich besser funktioniert
* in Scrapy oder vorher?
* Code im Repo, Daten nicht (weil zu groß)
* Bilddateien sind bisher noch mit drin
* sehr großes Framework, schwieriger Einstieg, viele Möglichkeiten
weiteres Vorgehen:
* Regeln aufstellen
* was man genau speichern will
* wie man es speichert
* auf die Laufzeit des Skriptes achten -> lieber öfter 30 minütiges Skript laufen lassen, als einmalig ein Skript eineinhalb Tage laufen lassen

* 1x im Monat Skript laufen lassen

## Planung
* an den bisherigen Stories weiter arbeiten und erweitern
für 17.12.
* multi-threading noch nicht für prototypen, erst nach Weihnachten angehen
* Gruppe für Erstellung Konzeption wo wir hin wollen
> * schriftlich
> * Präsentation erstellen
> * Rücksprache mit den anderen Gruppen
* Konzeption einer Speichermöglichkeit (Datenbank)
> * Art der Daten? Welche Daten? Abfragen geeignetes Format?
* Externen Crawler programmieren
* Optimierung des Prototypen

Vorschlag Wöhrle:
* solr nutzen

* Sprint bis 17.12.
* bis 10.12. erste Zwischenergebnisse
* bis 7.12. Zwischenergebnisse innerhalb der Gruppe teilen
