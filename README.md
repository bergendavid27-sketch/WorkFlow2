# WorkFlow

Aanvragen en orders bijhouden voor de werkplaats — een Progressive Web App.

## Wat doet het

- Kanban-bord met vier fasen: **Aanvraag → In behandeling → Offerte gemaakt → Order / Werkplaats**
- Per order: werkplaats status (Opgestart / Afmontage / Gereed), uren bijhouden, notities, offerte- en ordernummer
- Weekoverzicht van naderende deadlines
- Archief voor afgeronde opdrachten
- Exporteren naar CSV en printen als werkopdracht
- Werkt offline — alles wordt lokaal opgeslagen in de browser

## Installeren als app

1. Open de app in Chrome of Safari op je telefoon of computer
2. Klik op "Toevoegen aan beginscherm" (telefoon) of het installeer-icoontje in de adresbalk (desktop)

## GitHub Pages

1. Maak een nieuwe repository aan op GitHub
2. Upload alle bestanden uit deze map
3. Ga naar **Settings → Pages → Source: main branch / root**
4. De app is beschikbaar op `https://jouwgebruikersnaam.github.io/repositorynaam`

## Bestanden

```
index.html     — de volledige app
manifest.json  — PWA configuratie
sw.js          — service worker (offline werking)
icons/         — app-iconen
```

## Data

Alle data wordt opgeslagen in `localStorage` van de browser — er wordt niets naar een server gestuurd.
