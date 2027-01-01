# Card frames and export

The Card Editor uses [renderCard](card-renderer.mjs) to draw standard cards from artwork, localized text and the images in [assets](assets/). The frame supplies the paper texture and ornamentation. The renderer draws the artwork, title, icons, rules and credits on top.

## Frame selection

| Terrain key on the card | Active frame | Icon suffix |
| --- | --- | --- |
| `Symbiosis` (Vestige) | [Symbiosis_CardFrame.png](assets/Symbiosis_CardFrame.png) | `Symbiosis` |
| `Flow` | [Flow_CardFrame.png](assets/Flow_CardFrame.png) | `Flow` |
| `Verdant` | [Verdant_CardFrame.png](assets/Verdant_CardFrame.png) | `Verdant` |
| `Radiance` | [Radiance_CardFrame_v2.png](assets/Radiance_CardFrame_v2.png) | `Radiance` |
| Missing or unrecognized terrain | [Nomads_CardFrame_v2.png](assets/Nomads_CardFrame_v2.png) | `Nomads` |

The neutral fallback includes Events without a Terrain. The renderer selects filenames explicitly. When changing a filename, keep the Patron fallback in [Play](play.mjs) in sync with `renderCard`.

The upper medallions use `Type_<type>_<suffix>.svg`, where the type is `Entity`, `Event` or `Patron`. The lower medallions use the faction PNG selected by `factionSymbols`, or [Faction_Nomads_Cairn.png](assets/Faction_Nomads_Cairn.png) for neutral cards.

## Artwork and alignment

Each frame is a 1024 × 1536 px PNG. Keep the illustration window light, opaque and enclosed by a continuous outline. The renderer detects its interior, scales the artwork to cover the window, centers it and masks the overflow.

When changing the geometry of a frame, update `frameIconCenters`, `titlePlateCenters` and `frameVerticalInsets` in [card-renderer.mjs](card-renderer.mjs) as needed. Neutral alignment uses the key `Neutral`. Card titles use Alegreya Bold and rules text uses Nunito.

## Preview and export

- The drawing coordinates span 750 × 1050 units. Standard PNG export uses 1500 × 2100 px (5∶7). Previews can render at a smaller width.
- [Deck export](app.mjs) uses `renderCard` for standard cards and `drawFullArtCard` for full-art images. Export stops if a standard card reports clipped text.
- [CardSheetPDF](card-sheet-pdf.mjs) places up to nine 63 × 88 mm cards on an A4 sheet in a centered 3 × 3 grid.
