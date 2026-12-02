# Image credits

Placeholder photos for the mining-equipment launch (2026-10-12). Replace them with photos of CA HUB's own units when they are available. Keep the file paths so that no code changes are needed.

Do not use Sandvik, Komatsu or other manufacturer images without written permission from the brand or its local dealer.

## Licensed stock photos (free for commercial use, no attribution required)

| Site file | Source | Photographer | License | Edits |
|---|---|---|---|---|
| `public/hero/mining-hero.webp` | https://unsplash.com/photos/a-yellow-excavator-in-a-large-open-pit-1O_HNWeY0O4 | Abdul Basit | Unsplash License | Resized, webp |
| `public/equipment/crushers/jaw-crusher-1.webp` | https://unsplash.com/photos/a-large-red-rock-crushing-machine-in-a-quarry-P5eUB0PfElo | Valentin (@omikron) | Unsplash License | Resized, webp |
| `public/equipment/crushers/jaw-crusher-2.webp` | https://www.pexels.com/photo/industrial-crusher-machine-in-quarry-6109687/ | Piotr Arnoldes | Pexels License | Resized, webp |
| `public/equipment/crushers/cone-crusher-2.webp` | https://www.pexels.com/photo/heavy-machinery-on-a-construction-site-4946889/ | Hannu Iso-Oja | Pexels License | Resized, webp |
| `public/equipment/generators/diesel-generator-1.webp` | https://commons.wikimedia.org/wiki/File:Moscow,_Nagatino_i-land,_generators,_Mar_2026_02.jpg | Retired electrician | CC0 | Cropped, resized, webp |
| `public/equipment/drilling-rigs/drill-rig-1.webp` | https://www.pexels.com/photo/machine-with-giant-drill-15743467/ | Sona Gustian | Pexels License | Cropped to landscape, webp |
| `public/equipment/drilling-rigs/drill-rig-2.webp` | https://www.pexels.com/photo/sunset-mining-operations-in-indonesia-35592814/ | Griya yuda | Pexels License | Cropped to landscape, webp |
| `public/equipment/ball-mills/ball-mill-1.webp` | https://commons.wikimedia.org/wiki/File:LDCementFM10MW.jpg | LinguisticDemographer | Public domain | Resized, webp |
| `public/equipment/support/water-bowser-1.webp` | https://www.pexels.com/photo/tank-truck-watering-sand-heap-and-field-17168925/ | Rory C | Pexels License | Third-party company name blurred, webp |

## Company photos (existing site assets)

- `public/equipment/excavators/develon-dx220-*`, `public/equipment/wheel-loaders/develon-dl380-*` and `public/equipment/dump-trucks/scania-tipper-*` were moved from the previous site folders (`excavator/`, `loader/`, `scania/`, `car_types/`).
- **To confirm with Kenny:** does CA HUB still rent these exact units?

## Cut-outs (`*-cutout.webp`)

These are background-removed versions of the photos above, made locally with `rembg` (model `isnet-general-use`). They are used for the white and grey machine boxes. They have the same license as their source photo.

- The ball mill has no cut-out, because the result was unusable. The original photo is shown instead.
- The water-bowser cut-out was made from the blurred version, so the third-party company name stays hidden.

## Identity check (2026-12-02)

Each product image must show the machine that its label names. Evidence:

| Product | Image | Evidence | Result |
|---|---|---|---|
| Mobile Jaw Crusher | `jaw-crusher-1.webp` | The model name "SBM JAWMAX 300" is printed on the machine. JAWMAX is SBM's tracked jaw crusher. | Replaced. The old photo showed a Hartl crusher. Hartl builds jaw and impact crushers, and the source did not give the type. |
| Mobile Jaw Crusher | `jaw-crusher-2.webp`, cut-out | Tesab tracked unit with a belt-driven flywheel and a grizzly feeder. This is the jaw-crusher layout. | Kept |
| Cone Crusher & Screen | `cone-crusher-2.webp`, cut-out | Lokomo (Metso) plant with a cone crusher under the feed hopper and a screen deck. | Kept. It is now the main image. |
| Cone Crusher & Screen | `cone-crusher-1.webp` | It showed stationary conveyors and screens. No cone crusher was visible. | Removed. No verified free replacement was found. |
| Wheel loader | `develon-dl380-*` | The badge on the machine reads "DL380". Develon has no SD300 model. | The product was renamed from "SD300" to "DL380". The specs were set to DL380-7 values (≈ 20 t, ≈ 3.7 m³). |
| Excavator | `develon-dx220-*` | The badge reads "DX220A". | Correct |
| Diesel generator, Scania tipper, drill rig, ball mill, water bowser | all | Each image shows the named machine type. The ball mill photo is a cement finish mill, which is a type of ball mill. | Correct |
