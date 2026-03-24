# Lightship Portfolio — Master Plan

## Vision
Pixel-perfect recreation of the "Lightship" Figma design as a free, static website. An interactive storytelling portfolio exploring digital surveillance, data extraction, and "The Big Other" through nautical/ocean metaphors with hand-drawn illustrations.

## Target Users
- **Primary**: Portfolio visitors evaluating the designer's (Kavya's) work
- **Secondary**: Anyone interested in the themes of digital surveillance

## Problem Statement
The designer has a complete portfolio design in Figma that needs to become a live, publicly accessible website with exact visual fidelity.

## Tech Stack
| Layer | Choice | Rationale |
|-------|--------|-----------|
| Markup | HTML5 | Simplest, no build step needed |
| Styling | CSS3 (vanilla) | Full control over exact positioning, gradients, effects |
| Interaction | Vanilla JS | Minimal interactivity needed (navigation, scroll effects) |
| Fonts | Google Fonts (Agdasima) + self-hosted (Waterline, Quincy CF) | Exact design fidelity |
| Hosting | GitHub Pages | Free, static, reliable |
| Build | None | Direct file serving, zero config |

## Scope

### In Scope (MVP)
- 8 desktop pages faithfully recreating the Figma design
- Page-to-page navigation matching the hub page links
- All illustrations, typography, colors, and effects from the design
- Hosted publicly on GitHub Pages

### Out of Scope
- Mobile/responsive design (Figma shows desktop-only at 1440px)
- Animations beyond CSS transitions
- CMS or dynamic content
- Analytics or tracking
- SEO optimization

## Pages
1. **index.html** — Landing (Desktop-2): "Lightship" title, ocean, sailboat
2. **intro.html** — Second intro (Desktop-3): "Invisible eyes" text
3. **explore.html** — Navigation hub (Desktop-4): Shell links to stories
4. **little-fish.html** — "Little fish, Big fish" (Desktop-1): Data extraction story
5. **the-ocean.html** — "The Ocean" (Desktop-5): Surveillance revenue data
6. **monkeybait.html** — "MonkeyBait" (Desktop-6): Big Brother vs Big Other
7. **the-unfree-free.html** — (Desktop-7): TBD content
8. **the-machine.html** — "The Surveillance Machine" (Desktop-8): Body map

## Sprint Estimate
- **Sprint 0**: Project scaffold, assets, fonts, shared CSS
- **Sprint 1**: Landing + intro + navigation hub (pages 1-3)
- **Sprint 2**: Little Fish story page (longest page, 6903px)
- **Sprint 3**: The Ocean + remaining pages (4-8)
- **Sprint 4**: Polish, cross-page navigation, deployment

## Success Metrics
- Visual pixel-accuracy compared to Figma screenshots
- All pages load correctly on GitHub Pages
- All fonts render correctly
- All illustrations display at correct positions and sizes
