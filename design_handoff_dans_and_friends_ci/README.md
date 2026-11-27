# Handoff: dans and friends – Corporate Identity, Variante 2a "Raute neu"

## Overview
Corporate Identity for **dans and friends**, a Bavarian restaurant with modern cuisine (re-imagined classics such as Kronfleisch, Zoigl beer). The brand has three parts:
- **dans and friends** – main brand / Wirtshaus (restaurant)
- **Backstube** – in-house bakery (healthy but tasty; spelt, rye, sourdough)
- **Kleine Freunde** – kids' menu and kids' offering

Direction 2a "Raute neu": Bavarian white-blue without kitsch. The Bavarian lozenge (Raute) is used as a modern geometric pattern, combined with a condensed, heavy display type.

## About the Design Files
The files in this bundle are **design references created in HTML** – prototypes showing the intended look, not production code to copy. Recreate them in the target environment (website, menu print templates, signage, social templates) using its established patterns. If no codebase exists yet, choose an appropriate stack (e.g. Astro/Next.js + CSS for a website).

Open `Dans and Friends CI.dc.html` in a browser (keep `support.js` beside it). The file contains all explored variants; **only board `#2a` is approved** for implementation. Ignore 1a–1e and 2b–2e.

## Fidelity
**High-fidelity.** Colors, fonts, sizes and proportions are final. Dishes, prices and copy on the menu mockups are placeholders except where noted.

## Brand Elements

### 1. Primary logo (hero lockup)
- Background `#1B4FA0`, block 880×360 px in the reference.
- Grid: `1fr 220px`. Left = wordmark, right = Raute pattern panel.
- Wordmark: "DANS" / "AND FRIENDS" on two lines, uppercase, Big Shoulders Display 900, 96px, line-height 0.85, color `#FFFFFF`, no wrap.
- Tagline below (gap 12px): "Bayerische Küche, neu aufgelegt", Atkinson Hyperlegible 400, 16px, color `#A9CBEF`.
- Left column padding 36px, content bottom-aligned.

### 2. Raute pattern
- Checkerboard rotated 45° and squashed vertically → lozenges.
- CSS: inner absolutely positioned layer `inset:-150%`, `background: repeating-conic-gradient(#A9CBEF 0 25%, #FFFFFF 0 50%) 0 0 / 44px 44px; transform: scaleY(.62) rotate(45deg);`, parent `overflow:hidden`.
- Small version (border/strip): 16px tile, colors `#1B4FA0` / `#FFFFFF`, 18px high strip.
- Production tip: export as a seamless SVG tile for print.

### 3. Signet (D&F)
- Lozenge: 110×110 square, `background:#1B4FA0`, `transform: scaleY(.7) rotate(45deg)`.
- Text "D&F" inside, counter-transformed (`rotate(-45deg) scaleY(1.43)`), Big Shoulders Display 900, 40px, `#FFFFFF`.
- Use for favicon, app icon, stamps, stickers, social avatar.

### 4. Sub-brand lockups
Both: label "DANS AND FRIENDS" (Atkinson Hyperlegible 700, 13px) above name (Big Shoulders Display 900, uppercase, line-height 0.9), bottom-left aligned, padding 20px, color `#1B2A4A`.
- **Backstube**: background `#E2A72E` (Senf), name 56px.
- **Kleine Freunde**: background `#A9CBEF` (Föhnhimmel), name 48px.

## Applications (reference mockups)
1. **Speisekarte Wirtshaus** – white, 1px border `#E5E5E5`, padding 22px, gap 12px. Title "WIRTSHAUS" Big Shoulders 900 34px `#1B4FA0`. Items: name bold + description on a second line, price right-aligned, Atkinson 14px `#1B2A4A`. Raute strip at the bottom.
   Items: Kronfleisch – Kren, Schnittlauch-Öl – 19 · Obatzda neu – Brezn-Crunch, Radieserl – 9 · Zoigl vom Fass – 0,5 l – 4,8
2. **Brottüte Backstube** – kraft paper `#E9DCC4`, dashed white edge on top. Centered label: `#E2A72E` box, "BACKSTUBE" 36px Big Shoulders 900, sub-line "Dinkel · Roggen · Sauerteig" 12px. Claim: "Gesund. Und trotzdem gut." 12px.
3. **Kinderkarte Kleine Freunde** – background `#A9CBEF`, padding 22px. Title "KLEINE FREUNDE" 34px on 2 lines. Items on white tiles, padding 10px (Mini-Knödel mit Rahmsoße · 7, Kaiserschmarrn mit Apfel · 6). Drawing field at the bottom: 2px dashed `#1B4FA0` border, "Mal hier deinen Lieblingsteller", 13px.

## Design Tokens

### Colors
| Token | Name | Hex | Use |
|---|---|---|---|
| `--df-blue` | Königsblau | `#1B4FA0` | Primary, logo background, headlines |
| `--df-sky` | Föhnhimmel | `#A9CBEF` | Raute, tagline, Kleine Freunde |
| `--df-mustard` | Senf | `#E2A72E` | Backstube, accents |
| `--df-night` | Nacht | `#1B2A4A` | Body text on light backgrounds |
| `--df-white` | Weiß | `#FFFFFF` | Background, text on blue |
| (paper) | Kraft | `#E9DCC4` | Packaging only |

Contrast: white on `#1B4FA0` ≈ 7.6:1 ✓ · `#1B2A4A` on `#E2A72E` and on `#A9CBEF` ✓ · `#A9CBEF` on `#1B4FA0` ≈ 4.3:1 → use only at ≥16px.

### Typography (Google Fonts)
- **Display:** Big Shoulders Display – weights 800/900, always uppercase, line-height 0.85–0.9.
- **Text:** Atkinson Hyperlegible – 400/700, body text 14–16px, labels 12–13px.

Scale used: 96 / 56 / 48 / 40 / 36 / 34 · 16 / 14 / 13 / 12 px.

### Spacing & shapes
- Spacing: 6, 8, 10, 12, 16, 20, 22, 36 px.
- Corners: square (radius 0) everywhere. Rounded corners are not part of this direction.
- No shadows, no gradients.

## Assets
No raster images. Everything is type + CSS. Fonts: Google Fonts (`Big Shoulders Display`, `Atkinson Hyperlegible`). For print, export the logo, signet and Raute tile as vector (SVG/PDF).

## Open points
- Final dishes and prices are pending from the owner.
- The bakery may get a personal name (owner's wife) instead of "Backstube".
- A logo construction grid / safe zone has not been defined yet. Suggested safe zone: the height of the letter "D" on all sides.

## Files
- `Dans and Friends CI.dc.html` – design reference (board `#2a`)
- `support.js` – runtime needed to open the reference file in a browser
