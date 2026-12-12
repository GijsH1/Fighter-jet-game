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
| Muis | Draaien door de muis te bewegen — de cursor blijft midden (Tiny Skies-stijl); klik om te vergrendelen. Invoer wordt begrensd op realistische bochtsnelheden |
| Linkermuisknop / Spatie | Bordenkanon |
| Rechtermuisknop / F | Raket (na LOCK-ON) |
| ↑ / ↓ | Pitch (klimmen / duiken) |
| ← / → | Rollen |
| A / D | Roer (gieren) |
| W / S | Gashendel |
| P / Esc | Pauze (muis ontgrendelen pauzeert automatisch) |
| M | Geluid aan/uit |

## Gameplay

- **Ringen**: vlieg door de gouden ring voor +150 punten en +10 rompreparatie.
- **Dogfights**: vijandelijke jets achtervolgen je en vuren terug; houd ze in het
  vizier tot de LOCK-ON verschijnt en schiet een raket af, of pak ze met het kanon.
- **Terrein**: gegroefde bergketens tot ~2700 m, bossen, stranden, zee en wolken —
  vlieg te laag en je stort neer. Boven de 6000 m is het plafond.
- **Hoogtemeter**: hoogteband rechts in beeld plus uitlezing van snelheid,
  hoogte boven zeeniveau, hoogte boven de grond (rood onder 250 m — te laag!) en
  verticale snelheid.
- **Escalatie**: hoe langer je vliegt, hoe meer vijanden er spawnen.

## Physics

- **Krachtenmodel**: stuwkracht langs de neus, snelheidsafhankelijke luchtweerstand
  (+ stationaire sleep), zwaartekracht en lift langs de vliegtuigas — klimmen kost
  snelheid, duiken levert snelheid op.
- **Vlieg-inertie**: de snelheidsvector richt zich naar de neus; bij hoge snelheid
  vlieg je strak waar je heen kijkt, bij lage snelheid zakt en "mush" de jet.
- **Stall**: onder ~170 km/u neemt de roeirecht af en valt de neus naar de
  valrichting, met STALL-waarschuwing.
- **Relatieve muisbesturing**: muisbeweging = draaiing, de cursor blijft altijd midden;
  stop je met bewegen dan stopt de bocht. Invoer wordt gebufferd en met een maximaal
  toerental afgehandeld (~26°/s gieren, ~46°/s pitch), zodat bochten realistisch
  aanvoelen in plaats van ogenblikkelijk. De jet rollt automatisch mee in de bocht
  en recht zichzelf uit (max. ~66° bank) — geen doveralslag.

## Techniek

- Pure Three.js (r160 via ES-module import map), alles proceduraal gegenereerd:
  terrein via een deterministische hoogtefunctie, de spelersjet als F-22 Raptor
  (extruded 3D-model met twin nozzles en gloed), vijanden uit primitieven,
  1400 geïnstantieerde bomen, geluid via WebAudio-synthese. Geen assets, geen
  dependencies verder dan three.
