# Lightship Portfolio — Session Handoff

## Pipeline Status
- **Phase**: Planning COMPLETE → Ready for execution
- **Sprint Plan**: `sprints/sprint-plan.md`
- **Design Reference**: `DESIGN-REFERENCE.md`
- **Master Plan**: `docs/00-master-plan.md`

## Figma File
- **URL**: https://www.figma.com/design/vwYvAnp9aAHMmkXXz82W6D/Lightship-Figma
- **File Key**: vwYvAnp9aAHMmkXXz82W6D
- **MCP**: Installed and authenticated (HTTP, user scope)
- **Rate Limit**: Hit on Starter plan — 3 frames (Desktop 6, 7, 8) lack design context code

## What's Done
1. Figma MCP installed and authenticated
2. Full metadata extracted for ALL 8 frames (text, positions, structure)
3. Full design context (code + screenshots) for 5 frames: Desktop 1-5
4. All 44 image assets extracted from .fig file → `.fig-extract/images/`
5. 22 PNGs + 10 SVGs downloaded from Figma MCP → `assets/figma-exports/`
6. Design reference document written
7. Sprint plan created

## What's Next
Execute sprints 0-4 per `sprints/sprint-plan.md`:
1. Sprint 0: Scaffold, assets, fonts, shared CSS
2. Sprint 1: Landing + Intro + Navigation Hub
3. Sprint 2: Little Fish Big Fish (long page)
4. Sprint 3: The Ocean + remaining pages
5. Sprint 4: Polish + GitHub Pages deploy

## Key Design Data

### Fonts
- **Waterline Medium** (250px): "LIGHTSHIP" title — decorative, needs self-hosting
- **Quincy CF Thin** (128px, 40px, 32px): Section headings, quotes
- **Agdasima Bold/Regular** (32px, 24px): Body text, card labels (Google Fonts)

### Colors
- `#086772` — primary teal bg
- `#caeceb` — light teal bg
- `#1a656d` / `#195a61` — dark teal
- `#9d799f` — muted purple text
- `#8ebcc1` — light blue-green text
- `#b3f7ff` — bright cyan text
- `#f999f8` — pink glow
- `#203c49` — dark blue-teal
- `#32686f` — mid teal

### Visual Effects
- Pink glow line: `#f999f8` with `blur(4.85px)` + 20% opacity layer
- Blurred highlight boxes: `#195a61` with `blur(9.85px)`
- Background gradients: multi-stop teal-to-dark
- Revenue cards: radial gradient fills
- Title gradient text: `background-clip: text`

## Asset Locations
- `.fig-extract/images/` — All 44 raw images from .fig file (hash-named)
- `assets/figma-exports/` — Named, categorized exports (22 PNG + 10 SVG)
- `.fig-extract/previews/` — 400px thumbnails for reference

## Critical Notes
- Images from Figma MCP expire in 7 days — already downloaded locally
- Desktop-6, 7, 8 need to be built from metadata XML (all text/structure available)
- The design is 1440px desktop only — no responsive needed
- Waterline and Quincy CF are premium fonts — may need web alternatives or font files
