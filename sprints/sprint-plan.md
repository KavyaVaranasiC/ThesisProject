# Lightship — Sprint Plan

## Sprint 0: Project Scaffold & Assets
**Goal**: Set up project structure, prepare all assets, establish shared styles.

### Stories
- **S0-001**: Initialize git repo, create directory structure
- **S0-002**: Process and optimize all image assets (resize 2048px → web-appropriate, compress)
- **S0-003**: Set up font loading (Google Fonts for Agdasima, self-host Waterline + Quincy CF)
- **S0-004**: Create shared CSS (reset, variables, typography, colors, common elements)
- **S0-005**: Create base HTML template with shared head, meta tags

### Exit Criteria
- All images in `/assets/images/` at web-appropriate sizes
- Fonts load correctly
- CSS variables match the design color palette exactly
- Base HTML template renders blank page with correct background

---

## Sprint 1: Landing, Intro & Navigation Hub
**Goal**: Build the first 3 pages visitors see.

### Stories
- **S1-001**: Build index.html (Desktop-2) — Landing page with Lightship title, waves, boat, pink glow line, subtitle, arrow button
- **S1-002**: Build intro.html (Desktop-3) — Same layout as landing but with "invisible eyes" text and second line
- **S1-003**: Build explore.html (Desktop-4) — Navigation hub with underwater bg, shell illustrations, 5 story links, Big Other text
- **S1-004**: Wire navigation between landing → intro → explore, and explore → story pages

### Exit Criteria
- All 3 pages visually match Figma screenshots
- Navigation flow works: landing → intro → hub → stories
- Glowing pink line effect renders correctly
- Gradient text on "LIGHTSHIP" title works

---

## Sprint 2: Little Fish, Big Fish (Long-scroll Story)
**Goal**: Build the longest, most complex page (6903px).

### Stories
- **S2-001**: Header section — Banner image with "Little fish, Big fish" title + bubble decorations
- **S2-002**: Data types section — 6 bordered cards in 3x2 grid with categories + descriptions
- **S2-003**: Data market section — Text blocks about data brokers, globe + whale illustrations
- **S2-004**: Bigger fish section — Dark content block (#333 rectangle)
- **S2-005**: Surveillance eyes section — Eyes illustration, ellipse bubbles, cyan text columns about trackers
- **S2-006**: Extraction techniques section — 7 white-bordered cards with lock icons + 3 blurred highlight boxes + closing quotes
- **S2-007**: Background gradient — Full page gradient from #caeceb → #32686f → #203c49

### Exit Criteria
- All sections visually match the Figma screenshot
- Gradient background spans full 6903px height smoothly
- All illustration positions match Figma coordinates
- Typography matches: Quincy CF for headings, Agdasima for body

---

## Sprint 3: The Ocean & Remaining Pages
**Goal**: Build pages 5-8.

### Stories
- **S3-001**: Build the-ocean.html (Desktop-5) — Title with blur, revenue data grid, tracking text, sea creature illustrations
- **S3-002**: Build monkeybait.html (Desktop-6) — Big Brother vs Big Other, attention economy (build from metadata)
- **S3-003**: Build the-unfree-free.html (Desktop-7) — Build from metadata
- **S3-004**: Build the-machine.html (Desktop-8) — Surveillance Machine title + human body illustration

### Exit Criteria
- All 4 pages render correctly
- Revenue data cards on The Ocean page have correct gradient fills
- Body illustration positioned correctly on The Machine page

---

## Sprint 4: Polish & Deployment
**Goal**: Final quality pass and deploy to GitHub Pages.

### Stories
- **S4-001**: Cross-page navigation consistency — all links work, back buttons
- **S4-002**: Visual QA pass — compare every page against Figma screenshots
- **S4-003**: Image optimization — compress all PNGs, use appropriate sizes
- **S4-004**: Initialize GitHub repo and deploy to GitHub Pages
- **S4-005**: Verify live site loads correctly with all assets

### Exit Criteria
- All pages match Figma designs
- Site loads on GitHub Pages URL
- All images load, all fonts render
- Navigation works across all pages

---

## FR Coverage Matrix

| Page | Sprint | Figma Frame | Design Context | Status |
|------|--------|-------------|----------------|--------|
| index.html | S1 | Desktop-2 (2:2) | Full code + screenshot | Ready |
| intro.html | S1 | Desktop-3 (3:19) | Full code + screenshot | Ready |
| explore.html | S1 | Desktop-4 (4:27) | Full code + screenshot | Ready |
| little-fish.html | S2 | Desktop-1 (1:2) | Full code + screenshot | Ready |
| the-ocean.html | S3 | Desktop-5 (10:78) | Full code + screenshot | Ready |
| monkeybait.html | S3 | Desktop-6 (10:158) | Metadata only | Build from metadata |
| the-unfree-free.html | S3 | Desktop-7 (11:163) | Metadata only | Build from metadata |
| the-machine.html | S3 | Desktop-8 (11:165) | Metadata only | Build from metadata |
