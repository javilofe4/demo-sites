# Demo Sites Portfolio

Statische Demo-Websites fuer kleine lokale Unternehmen in Deutschland. Alle Demos nutzen nur HTML und CSS, keine Backends, keine externen Bilder und keine kostenpflichtigen Dienste.

## Verfuegbare Demos

- `restaurant-classic`: Traditionelles deutsches oder europaeisches Restaurant mit editorialem Hero, Speisekarte, Oeffnungszeiten, Karte und Galerie.
- `cafe-modern`: Modernes Cafe oder Brunch-Konzept mit lebendigen Foodbildern, QR-Menue-CTA, Social-Bereich, Specials und Kontakt.
- `hotel-guesthouse`: Kleines Hotel, Pension oder Gaestehaus mit ruhigem Zimmer-Hero, Buchungsleiste, Zimmerkarten, Fruehstueck, Lage und Anfrage.
- `organic-apiary`: Lokale Imkerei, Bio-Produzent oder Hofladen mit produktnahen Honigkarten, Arbeitsweise, Saison, Abholung und Bestellanfrage.

## Lokal ansehen

Die Seiten sind reine statische Dateien. Oeffne eine dieser Dateien direkt im Browser:

- `restaurant-classic/index.html`
- `cafe-modern/index.html`
- `hotel-guesthouse/index.html`
- `organic-apiary/index.html`

Optional kann ein einfacher lokaler Server genutzt werden:

```powershell
python -m http.server 8080
```

Danach im Browser:

- `http://localhost:8080/restaurant-classic/`
- `http://localhost:8080/cafe-modern/`
- `http://localhost:8080/hotel-guesthouse/`
- `http://localhost:8080/organic-apiary/`

## Demo fuer echte Kunden duplizieren

1. Einen Demo-Ordner kopieren, zum Beispiel `restaurant-classic` nach `kunde-gasthof-mueller`.
2. In `index.html` Name, Adresse, Texte, Telefonnummer, E-Mail, Preise und CTAs ersetzen.
3. In `site.css` nur Farben, kleine Akzente und besondere Client-Details anpassen.
4. Die Imports auf `../shared/...` unveraendert lassen, solange der neue Ordner neben den anderen Demo-Ordnern liegt.
5. Bilder in `assets/images/` durch echte Kundenfotos ersetzen, falls vorhanden.

## Shared CSS

- `shared/base.css`: Reset, Typografie, Farbvariablen, Layout-Grundlagen und Container.
- `shared/components.css`: Wiederverwendbare Bausteine wie Header, Hero, Sections, Cards, CTAs, Buttons, Kontaktblock, Footer, Grids, Galerie- und Kartenplatzhalter.
- `shared/utilities.css`: Kleine Helfer fuer Abstaende, Text, flexible Gruppen und responsive Sichtbarkeit.

Jede Demo importiert die drei Shared-Dateien und danach die eigene `site.css`. Dadurch bleiben die Demos konsistent, aber pro Branche schnell anpassbar.

## Anpassen

- Farben: In der jeweiligen `site.css` die CSS-Variablen `--color-bg`, `--color-primary`, `--color-primary-strong`, `--color-accent` und `--color-surface-soft` aendern.
- Texte: In `index.html` die deutschen Beispieltexte direkt ersetzen.
- Sektionen: Ganze `<section>`-Bloecke koennen kopiert, entfernt oder neu sortiert werden.
- CTAs: Buttons sind normale Links. `href="tel:..."`, `href="mailto:..."`, PDF-Links oder Formularseiten koennen schnell eingesetzt werden.
- Bilder: Jede Demo nutzt lokale Bilder aus dem jeweiligen `assets/images/`-Ordner. Fuer echte Kunden koennen die Dateien bei gleichem Namen ersetzt oder im HTML/CSS neu referenziert werden.

## Lokale Assets

Jede Demo hat eine eigene Asset-Struktur:

- `restaurant-classic/assets/images/restaurant-hero.png`
- `cafe-modern/assets/images/cafe-brunch.png`
- `hotel-guesthouse/assets/images/guesthouse-room.png`
- `organic-apiary/assets/images/apiary-products.png`

Die Bilder sind lokal eingebunden und werden fuer Hero, Karten, Galerie oder Produktbereiche mit unterschiedlichen CSS-Crops genutzt. Es gibt keine Remote-Bild-URLs.

## Zielkunden

- Restaurant: Gasthaeuser, klassische Restaurants, Biergaerten, Familienbetriebe.
- Cafe: Cafes, Brunch-Spots, Konditoreien, kleine Baeckereien mit Sitzbereich.
- Hotel: Pensionen, Ferienzimmer, kleine Stadthotels, Landgasthoefe.
- Imkerei: Imkerinnen und Imker, Hoflaeden, Bio-Produzenten, regionale Geschenk- und Feinkostanbieter.

## Nutzen fuer schnelle Kundengewinnung

Diese Demos zeigen konkrete Ergebnisse statt abstrakter Leistungsbeschreibungen. Fuer Erstgespraeche kann eine passende Demo geoeffnet, live angepasst und als Grundlage fuer ein kleines Website-Angebot genutzt werden. Durch gemeinsame Komponenten bleibt die Umsetzung schnell, die Qualitaet einheitlich und die Anpassung pro Branche ueberschaubar.

## Naechste Verbesserungen

- Generierte Demo-Bilder durch echte Kundenfotos lokal ersetzen.
- Kleine Kontaktformulare als statische Formular-Integration ergaenzen, falls ein Kunde einen Anbieter nutzt.
- Druckbare Speisekarten oder Preislisten als PDF verlinken.
- Optional je Demo eine zweite Farbvariante anlegen.
