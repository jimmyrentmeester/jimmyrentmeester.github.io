# CLAUDE.md

Portfoliosite met werklog van eigen iOS-apps, een case, een cv en de support- en
privacypagina's van de apps. Statische HTML op GitHub Pages, zonder build-stap.

## Alles is openbaar
GitHub Pages publiceert de hele repo, ook `.md`-bestanden, `.claude/` en `scripts/`.
Commits, branches en pull requests zijn ook openbaar. Zet nergens privé-informatie
of geheimen in. Twijfel je, laat het weg en vraag het de eigenaar.

## Structuur
- `index.html` (EN, `/`) en `nl/index.html` (NL, `/nl/`): de homepages.
- `cv/` en `nl/cv/`: cv-pagina's met pdf. `assets/`: gedeelde css, js en beelden.
- `babybeam/`, `wristvault/`, `gridbreaker/`, `battlefold/`, `mixprint/`: app-pagina's
  met support en privacy. Ze hebben hun eigen stijl. `stillwater/`: los experiment.
- `sitemap.xml`, `robots.txt`, `404.html`, `og.jpg`, `og-nl.jpg`.
- Lokaal bekijken: `python3 -m http.server 4173` (zie `.claude/launch.json`).
- `gridbreaker/` en `babybeam/` hebben een bronkopie in hun app-repo (`docs/site/`).
  Die kopieën lopen achter op deze repo. Vergelijk eerst voordat je iets synchroniseert.

## Automatische cijfers
- `app-ratings.yml` draait dagelijks om 06:17 UTC: `scripts/update-ratings.py` haalt
  ratings uit Apple's publieke lookup-API en schrijft ze tussen `<!--rating:ID-->` en
  `<!--/rating-->` in beide homepages.
- `app-downloads.yml` draait dagelijks om 06:43 UTC: `scripts/update-downloads.py`
  telt downloads sinds lancering uit de Sales Reports van App Store Connect, houdt het
  totaal bij in `downloads-cache.json` en schrijft het tussen `<!--downloads:ID-->` en
  `<!--/downloads-->`, plus de peildatum tussen `<!--asof-->` en `<!--/asof-->`.
  Onder de 50 downloads blijft het veld leeg.
- Beide pushen direct naar `main`. Zonder API-sleutel in de repo-secrets slaat het
  downloadscript stil over: controleer de peildatum op de site.
- Pas deze cijfers en markeringen nooit met de hand aan.
- Nieuwe app op de homepage: id toevoegen aan `APPS` in `update-downloads.py`, rating-
  en downloadmarkering in beide homepages, en de pagina's in `sitemap.xml`.

## Cv
Het cv staat dubbel: in `cv/index.html` en `nl/cv/index.html`, en in `DATA` in
`scripts/cv-pdf/build.py`. Wijzig altijd allebei en bouw de pdf's opnieuw:
`python3 scripts/cv-pdf/build.py` en daarna `node scripts/cv-pdf/render.js`
(Node en Playwright nodig). Geen adres, telefoonnummer of geboortedatum.

## Werkafspraken
- Deze repo en alles erin is openbaar. Geen privé-informatie of geheimen, ook niet in
  commits en pull requests.
- Eén taak per thread, met een eigen branch. Op de Mac ook een eigen worktree. Twee
  taken werken nooit tegelijk aan dezelfde bestanden.
- Werk in de cloud, behalve als iets alleen op de Mac kan.
- Haal vlak voor het mergen de nieuwste `main` binnen: de dagelijkse cijfers wijzigen
  de homepages.
- Wijzig NL en EN altijd samen. Wijzigt het cv, werk dan de HTML, `build.py` en de
  pdf's bij.
- Bezoekers doen geen verzoeken aan externe diensten: geen trackers, externe
  lettertypen of scripts.
- Elke bewering is controleerbaar en elk cijfer heeft een periode en bron. Verzin niets.
- Controleer elke wijziging in de browser, op telefoon- en desktopbreedte, in beide
  talen. Zet geen privé-informatie in schermafbeeldingen.
- Een push naar `main` staat direct live; er zijn geen tests en geen preview-adressen.
  Mergen is publiceren: merge een wijziging aan de site pas na akkoord van de eigenaar
  in de thread van die taak, met een voorbeeld erbij.
- Voeg bestanden één voor één toe aan een commit, nooit alles tegelijk.
