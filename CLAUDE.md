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
  met support en privacy, elk in eigen stijl. `stillwater/`: los experiment.
- Mixprint staat bewust niet op de homepage, in het cv, in `APPS` of in de sitemap; er
  is alleen een productpagina met support en privacy. Een app toevoegen of weghalen alleen na akkoord.
- `sitemap.xml`, `robots.txt`, `404.html`, `og.jpg`, `og-nl.jpg`.
- `CNAME`: eigen domein jimmyrentmeester.nl (DNS bij Cloudflare, alleen DNS, geen proxy). Absolute URL's gebruiken dat domein. Uitzondering: `babybeam/` en `gridbreaker/` tot hun app-repo's zijn bijgewerkt.
- Lokaal bekijken: `python3 -m http.server 4173` (zie `.claude/launch.json`).
- `gridbreaker/` en `babybeam/` hebben een kopie in hun app-repo (`docs/site/`); houd die
  gelijk. `deploy_site.sh` in GRID_BREAKER zet die kopie met `--delete` over `gridbreaker/`
  en pusht naar `main`: een oudere kopie zet de live pagina terug.
- Het takenbord van deze site staat lokaal op de Mac in `~/.claude/kanban/`, niet hier.

## Automatische cijfers
- `app-ratings.yml` (dagelijks 06:17 UTC): `scripts/update-ratings.py` schrijft ratings uit
  Apple's lookup-API tussen `<!--rating:ID-->` en `<!--/rating-->` in beide homepages.
- `app-downloads.yml` draait dagelijks om 06:43 UTC: `scripts/update-downloads.py`
  telt downloads sinds lancering uit de Sales Reports van App Store Connect, houdt het
  totaal bij in `downloads-cache.json` en schrijft het tussen `<!--downloads:ID-->` en
  `<!--/downloads-->`, plus de peildatum tussen `<!--asof-->` en `<!--/asof-->`.
  Onder de 50 downloads blijft het veld leeg.
- Beide pushen direct naar `main`. Zonder API-sleutel in de repo-secrets slaat het
  downloadscript stil over: controleer de peildatum op de site.
- Pas deze cijfers en markeringen nooit met de hand aan.
- Nieuwe app op de homepage: id in `APPS` in `update-downloads.py`, rating- en
  downloadmarkering in beide homepages, en de pagina's in `sitemap.xml`.

## Cv
Het cv staat dubbel: in `cv/index.html` en `nl/cv/index.html`, en in `DATA` in
`scripts/cv-pdf/build.py`. Wijzig altijd allebei en bouw de pdf's opnieuw:
`python3 scripts/cv-pdf/build.py` en daarna `node scripts/cv-pdf/render.js`
(Node en Playwright nodig). Geen adres, telefoonnummer of geboortedatum.

## Werkafspraken
- Eén taak per thread, met een eigen branch. Op de Mac ook een eigen worktree. Twee
  taken werken nooit tegelijk aan dezelfde bestanden.
- Werk in de cloud, behalve als iets alleen op de Mac kan.
- Haal vlak voor het mergen de nieuwste `main` binnen (dagelijkse cijfers).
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
