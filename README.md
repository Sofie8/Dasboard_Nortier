# Nortier × Eco-GenX – Register grondpartijen

Interactieve website met per grondpartij het oordeel (verkeerslicht, klassen LN / Wonen / Industrie),
het advies van Eco-GenX, potproeven (% daling, jaren tot LN, haalbaarheid), een partijvergelijker en
downloads (PDF-rapport A4, Excel, lange tabel voor Python).

De site leest alles uit de Excel-bestanden in de map `data/`. Er is geen server of databank nodig.

## Online zetten met GitHub Pages

1. Maak op GitHub een nieuw repository, bv. `nortier-grondpartijen` (Public).
2. Klik op **Add file → Upload files** en sleep de **inhoud** van deze map erin
   (`index.html`, `.nojekyll`, `README.md` en de mappen `lib` en `data`). Klik op **Commit changes**.
3. Ga naar **Settings → Pages**. Kies bij *Source*: **Deploy from a branch**, branch **main**, map **/ (root)**, en klik op **Save**.
4. Na 1 à 2 minuten staat de site op `https://<jouw-gebruikersnaam>.github.io/nortier-grondpartijen/`.

## Gegevens bijwerken

- **Nieuw staal of nieuw jaar:** open het Excel-bestand van de partij in `data/`, voeg rechts een kolom toe
  (kopregels invullen, waarden eronder in `Pollutants_soil` en, als je ze hebt, in `Pollutants_soil_GSSD`).
- **Advies:** tabblad `Advies` (beslissing, datum, advies, *Zichtbaar voor Nortier* = ja/nee, conclusie potproef).
- **Opvolging van de hoop:** tabblad `Opvolging` (datum, wat, planten, additief, dosis, debiet).
- **Nieuwe partij:** kopieer een bestaand bestand, pas tabblad `Info` aan (nieuwe partijcode GBZ-JJ-NNN) en
  zet de bestandsnaam in `data/batches.json`.
- Laad het gewijzigde bestand op in GitHub (map `data`, zelfde naam, *Commit changes*). Na een minuut staat het online.

## Lokaal bekijken

Dubbelklikken op `index.html` werkt niet (de browser mag dan geen bestanden inlezen). Gebruik in deze map:

```
python -m http.server 8000
```

en open `http://localhost:8000`.

## Let op

- Een GitHub Pages-site is **publiek**: iedereen met de link kan de gegevens zien en de Excel-bestanden downloaden.
- De site kan niets opslaan: advies, opvolging en wijzigingen gaan via de Excel-bestanden.
