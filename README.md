# Operation Stormfalcon — 3D Fighterjet Vluchtsimulator

Een complete 3D-vluchtsimulator in één bestand (`index.html`), gebouwd met
[Three.js](https://threejs.org/). Geen installatie, geen build-stap — open het
bestand in je browser en vlieg.

## Spelen

Optie 1 — direct openen:

1. Download of clone deze repo.
2. Dubbelklik op `index.html` (internetverbinding nodig voor Three.js via CDN).

Optie 2 — via een lokale server (betrouwbaarste):

```bash
python -m http.server 8000
# daarna: http://localhost:8000
```

## Besturing

| Toets | Actie |
|---|---|
| ↑ / ↓ | Pitch (klimmen / duiken) |
| ← / → | Rollen |
| A / D | Roer (gieren) |
| W / S | Gashendel |
| Spatie | Bordenkanon |
| F | Raket (na LOCK-ON) |
| P / Esc | Pauze |
| M | Geluid aan/uit |

## Gameplay

- **Ringen**: vlieg door de gouden ring voor +150 punten en +10 rompreparatie.
- **Dogfights**: vijandelijke jets achtervolgen je en vuren terug; houd ze in het
  vizier tot de LOCK-ON verschijnt en schiet een raket af, of pak ze met het kanon.
- **Terrein**: bergen, zee en wolken — vlieg te laag en je stort neer. Boven de
  6000 m is het plafond.
- **Escalatie**: hoe langer je vliegt, hoe meer vijanden er spawnen.

## Techniek

- Pure Three.js (r160 via ES-module import map), alles proceduraal gegenereerd:
  terrein via een deterministische hoogtefunctie, vliegtuigen uit primitieven,
  geluid via WebAudio-synthese. Geen assets, geen dependencies verder dan three.
