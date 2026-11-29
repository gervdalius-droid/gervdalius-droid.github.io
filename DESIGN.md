---
name: Dalius Gervinskas
description: An operator's portfolio drawn as an A3 shop-drawing set on a green cutting mat.
colors:
  mat: "#1d5640"
  mat-deep: "#164532"
  mat-ink: "#e6efe9"
  mat-soft: "#a9c6b6"
  paper: "#fcfcfa"
  ink: "#16181b"
  ink-2: "#474c54"
  ink-3: "#6b717a"
  line: "#c6cacf"
  hair: "#e1e3e5"
  fill: "#efefec"
  fill-2: "#dfe1dd"
  dim: "#1f5fa8"
  dim-deep: "#174b86"
  dim-soft: "#e6eef8"
  cam: "#d4621f"
  cam-ink: "#a4460c"
  dowel: "#24806f"
  dowel-ink: "#1b6457"
  panel-top: "#f7f7f4"
  panel-front: "#ecece8"
  panel-side: "#dcdedb"
typography:
  display:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2.7rem, 5.2vw, 5.2rem)"
    fontWeight: 720
    lineHeight: 0.98
    letterSpacing: "-0.012em"
    fontVariation: "'wdth' 72"
  headline:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2.1rem, 3.6vw, 3.6rem)"
    fontWeight: 720
    lineHeight: 0.98
    letterSpacing: "-0.012em"
    fontVariation: "'wdth' 72"
  title:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(1.45rem, 1.9vw, 1.85rem)"
    fontWeight: 720
    lineHeight: 1.05
    letterSpacing: "-0.012em"
    fontVariation: "'wdth' 72"
  dimension:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(1.55rem, 2vw, 2rem)"
    fontWeight: 700
    lineHeight: 1
    fontFeature: "'tnum'"
    fontVariation: "'wdth' 76"
  view-title:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "15px"
    fontWeight: 650
    fontVariation: "'wdth' 88"
  lede:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(1.08rem, 1.25vw, 1.25rem)"
    fontWeight: 400
    lineHeight: 1.45
  body:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "'tnum'"
  label:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "12.5px"
    fontWeight: 700
    letterSpacing: "0.06em"
  field-label:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.25
rounded:
  none: "0px"
  tab: "2px"
  balloon: "50%"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "18px"
  xl: "22px"
  gutter: "clamp(16px, 3.2vw, 44px)"
  sheet-gap: "clamp(28px, 4vw, 56px)"
  section: "clamp(28px, 3.4vw, 48px)"
components:
  button-primary:
    backgroundColor: "{colors.dim}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "0 20px"
    height: "46px"
    typography: "{typography.body}"
  button-primary-hover:
    backgroundColor: "{colors.dim-deep}"
    textColor: "{colors.paper}"
  button-secondary:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0 20px"
    height: "46px"
  button-secondary-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  button-on-mat:
    backgroundColor: "{colors.mat-deep}"
    textColor: "{colors.mat-ink}"
    rounded: "{rounded.none}"
    padding: "0 14px"
    height: "38px"
  button-on-mat-hover:
    backgroundColor: "{colors.mat-ink}"
    textColor: "{colors.mat-deep}"
  filter-chip:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0 14px"
    height: "38px"
  filter-chip-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  balloon:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.balloon}"
    size: "46px"
  balloon-hot:
    backgroundColor: "{colors.dim}"
    textColor: "{colors.paper}"
  table-row-hot:
    backgroundColor: "{colors.dim-soft}"
    textColor: "{colors.ink}"
  title-block-go:
    backgroundColor: "{colors.dim}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "14px"
---

# Design System: Dalius Gervinskas

## Overview

**Creative North Star: "The Shop Drawing Set"**

The site is a set of A3 manufacturing drawings laid on a green self-healing cutting mat. Each section is one sheet: off-white paper, a heavy black frame with zone ticks in the margin, linework in near-black ink at two weights, and a single measuring blue that carries every number, link and live state. The career reads as an exploded cabinet assembly whose panels are the tools; the title block, the corner of every real drawing that holds name and contact, is where the visitor gets in touch.

Density is that of a working drawing: ruled tables, small field labels, tabular figures, many thin hairlines, generous margins inside the frame. Nothing is rounded except the things a draughtsman draws round (balloons, status marks, pins). Depth exists in exactly two places: the paper lifting off the mat, and the isometric shading of the panels in the drawing. Colour beyond ink and blue is used by role only, borrowed from the cabinet creator's joint colours and recoloured to status.

The world rejects the dark card-grid developer portfolio and the cream editorial résumé. It is a document someone printed and laid down on a bench, not an app UI.

**Key Characteristics:**
- Green cutting mat ground with a 20px and 200px grid; paper sheets float on it.
- Each sheet framed in 2px ink with A–F / 1–8 zone ticks in the margin.
- Archivo variable: condensed width (72%) for lettering, normal width for text, tabular figures everywhere.
- Dimension blue for measurements, links, primary actions and the hover link between drawing and table.
- Status shown by mark pattern and colour together: solid teal, blue dot-in-ring, half-filled orange, dashed grey.
- Numbered circle balloons, ruled parts tables, title blocks with small field labels.
- Square corners, flat paper, one authored load motion.

## Colors

A drafting palette: green mat, white paper, black ink, one measuring blue, and two role colours that appear only as status.

### Primary
- **Dimension Blue** (dim): every dimension line and its number, every text link, the primary button, the title-block "Get in touch" bar, focus rings, selection, and the hot state of balloons, panels and table rows. If it is blue, it is measured, linked or currently pointed at.
- **Deep Dimension Blue** (dim-deep): hover for blue fills only (primary button, title-block bar).
- **Blue Wash** (dim-soft): the background of a hot table row or note, and the flash when a parts-list row is jumped to.

### Secondary
- **Dowel Teal** (dowel): status "in use", the solid filled mark. Text beside it uses **Deep Teal** (dowel-ink) for contrast.

### Tertiary
- **Cam Orange** (cam): status "in progress", the half-filled mark, and the cam joint dashes in the drawing. Text beside it uses **Burnt Cam** (cam-ink); the bright orange never carries text.

### Neutral
- **Cutting Mat Green** (mat): the page ground, gridded with white lines at 8.5% and 3.5% opacity (200px and 20px pitch).
- **Deep Mat** (mat-deep): the sticky top bar (at 82–94% opacity with blur) and on-mat button hover text.
- **Mat Chalk** (mat-ink) and **Mat Sage** (mat-soft): text and nav on the mat; sage is the resting nav and footer colour, chalk the active one.
- **Drawing Paper** (paper): every sheet, dialog, balloon fill and secondary button.
- **Drawing Ink** (ink): frames, linework, headings, body emphasis, table rules.
- **Ink 2** (ink-2): running prose and descriptions.
- **Ink 3** (ink-3): field labels, view-title scale notes, "built first as" columns, zone ticks, status "built".
- **Pencil Line** (line) and **Hairline** (hair): section dividers inside a sheet and row rules inside tables.
- **Panel Fill** (fill, fill-2): table header bands and screenshot backings; fill-2 is muted text on an inked chip.
- **Panel Top / Front / Side** (panel-top, panel-front, panel-side): the three isometric faces of every panel in the exploded drawing, lightest on top.

### Named Rules
**The Measured Blue Rule.** Blue belongs to measurement, links and the current pointer. Never use it as decoration, a section tint, or a heading colour.

**The Pattern-Not-Tint Rule.** Status is a mark shape plus a colour plus a word: solid teal "In use", blue dot in a ring "Live", half-filled orange "In progress", dashed grey ring "Built". Never signal status by colour alone.

**The Role Colour Rule.** Teal and orange exist only as status marks and joint lines. They never fill a button, background or heading.

## Typography

**Display Font:** Archivo variable (self-hosted, weight 100–900, width 62–125%), with system-ui fallback
**Body Font:** Archivo at normal width
**Label/Mono Font:** none; figures use Archivo's tabular numerals (`font-variant-numeric: tabular-nums` on body)

**Character:** One family doing two jobs, the way drawing lettering and the notes beside it share a hand: condensed and heavy for headings and numbers, normal width for reading.

### Hierarchy
- **Display** (720, clamp 2.7–5.2rem, 0.98, width 72%): the sheet-1 h1 only. The worxmax wordmark on sheet 4 runs larger (clamp 3.4–6rem, 760, 0.9) as the product name.
- **Headline** (720, clamp 2.1–3.6rem, 0.98, width 72%): one per sheet; the contact title block's h2 runs to 4.2rem.
- **Title** (720, clamp 1.45–1.85rem, 1.05, width 72%): detail views, products, experience groups.
- **Dimension** (700, clamp 1.55–2rem, width 76%, blue): numbers inside dimension lines; scaled to 1.15–1.4rem inside detail columns.
- **View title** (650, 15px, width 88%): the underlined drawing label, followed by a lighter ink-3 note such as a scale.
- **Lede** (400, clamp 1.08–1.25rem, 1.45, ink-2): max 34ch.
- **Body** (400, 17px, 1.5): prose capped at 62ch, ink-2, with ink bold for emphasis.
- **Label** (700, 12.5px, 0.06em, uppercase): definition-list terms in detail views and detail sheets (Problem, Result).
- **Field label** (400, 11px, ink-3): the small caption above every title-block value.
- **Table header** (650–700, 12px) on a fill band with a 2px ink rule below.

### Named Rules
**The View Title Rule.** A view title sits under its heading or view, never above it as an eyebrow. It names the drawing ("General arrangement", "Detail views", "Process sheet") with a 2px ink underline, then an ink-3 note.

**The Two Widths Rule.** Condensed width is for lettering (headings, numbers, name, balloons). Text that is read in lines is never condensed.

## Layout

Sheets stack in a single column on the mat with a fluid gap (sheet-gap) and page gutter (gutter), each capped at 1680px and centred. Inside, the paper has a small margin (10–18px) before the 2px frame, and the frame has generous inner padding (20–48px top, 18–52px sides). Sheets close with a title-block strip flush to the bottom-right corner of the frame.

Compositions are asymmetric two-column splits on fr ratios: 5/7 for the general arrangement and products, 7/5 for detail views (alternating sides), 8/4 for the process stage and detail-sheet dialog. The secondary view grid is 12 columns with spans 7+5 then 4+4+4. Sections inside a sheet are separated by a 1px line rule, not by space alone. Head blocks get clamp 28–52px below them.

Breakpoints:
- **1060px**: the general arrangement goes to one column (h1, lede, actions, then drawing, then parts table); top-bar nav drops its text labels to numbered rings.
- **900px**: detail views, products, stage, experience and dialogs go to one column; contact title block reflows to 2 columns.
- **760px**: the process rail scrolls horizontally; the experience chain SVG swaps for a vertical list.
- **620px**: zone ticks hide, sheet margin drops to 6px, title blocks go 2-up, the parts list becomes stacked cards, the QR cell hides.

## Elevation & Depth

Depth is physical, not interface. The paper sheet lifts off the mat with a long soft drop; the open detail sheet lifts higher. Everything on the paper is flat: borders and ruled lines do the separating. Inside the exploded drawing, depth is drawn with isometric face shading (panel-top / front / side), as on a real assembly drawing.

### Shadow Vocabulary
- **Sheet on mat** (`box-shadow: 0 22px 48px -22px rgba(4,20,12,.65), 0 3px 8px -2px rgba(4,20,12,.35)`): every sheet.
- **Lifted sheet** (`box-shadow: 0 30px 80px -20px rgba(0,0,0,.6)`): the detail-sheet dialog, over a `rgba(14,40,28,.72)` mat-tinted backdrop.
- **Pin** (`box-shadow: 0 3px 8px -2px rgba(0,0,0,.35)`): numbered pins placed over a screenshot, so they read as sitting on top of it.

### Named Rules
**The Flat Paper Rule.** Nothing on the paper casts a shadow except pins over screenshots. Tables, buttons, chips and title blocks are separated by ink lines.

## Shapes

Square corners everywhere (0px), as cut board and printed sheets are. The only round forms are the ones drafting uses: balloons, status marks, numbered notes and pins (50%). The top-bar nav active background is the one 2px exception.

Lines come in a fixed set of weights: 2px ink for frames, tables, buttons and title blocks; 1.5px ink for screenshot borders, chips and dimension lines; 1px for internal title-block dividers and section rules; hairlines for table rows. Dashed lines mean "connection" (process rail, joint lines) or "built, not running" (status). Lists use a short blue tick instead of a bullet.

## Components

### Buttons
Squared, inked and plain, like a stamp on a drawing.
- **Shape:** square (0px), 2px border, min-height 46px, 0 20px padding, 16px / 620 weight, optional inline SVG arrow.
- **Primary:** dimension blue fill and border, paper text; one per view at most ("See the work").
- **Hover / Focus:** primary deepens to dim-deep; secondary inverts to ink fill with paper text; active nudges down 1px; focus is a 2px blue outline offset 3px.
- **Secondary:** paper fill, ink border and text.
- **On-mat:** transparent with chalk border and text, 38px tall; hover fills chalk with deep-mat text. Used in the top bar ("Contact").
- **Text link:** blue, 620 weight, 1.5px underline that thickens to 2.5px on hover.

### Chips
- **Filter chips:** square, 1.5px ink border, paper fill, 38px tall, a muted count in ink-3. Hover fills panel grey; pressed inverts to ink fill and paper text.
- **Stack tags:** square, 1.5px pencil-line border, 13.5–14px / 560, not interactive.
- **Flow chain:** boxed steps joined by small arrows; the worxmax step is inverted ink.

### Cards / Containers
There are no cards. Containers are sheets, frames, ruled tables and bordered screenshots.
- **Corner Style:** square.
- **Background:** paper for sheets; panel fill behind screenshots.
- **Shadow Strategy:** see Elevation; sheets only.
- **Border:** 2px ink frame; screenshots 1.5px ink.
- **Internal Padding:** frame 20–48px; title-block cells 9–20px.

### Navigation
The top bar is the drawing-set index: sticky, 60px, deep mat with blur, name at left in condensed 700, sheet links in the centre as numbered circle rings plus a label in sage, active sheet in white on a 10% white wash, the on-mat button at right. Under 1060px labels drop and only rings remain; under 620px only the active sheet keeps its label.

### Status Marks
A 12px ring followed by a 13.5px / 560 word. In use: solid teal disc, deep-teal text. Live: blue ring with a 3px blue centre dot, blue text. In progress: orange ring half-filled left, burnt-orange text. Built: dashed ink-3 ring, ink-3 text. A legend repeats them above the full parts list.

### Dimension Lines
A key number drawn as a measurement: a 1.5px blue line with filled arrowheads and end extension lines, the number centred on a paper knockout in condensed 700 blue, a 15px ink-2 caption below with an optional ink-3 qualifier. Laid out in an auto-fit grid (min 190px). Every stated result on the site is drawn this way.

### Balloons, Parts Tables and Notes
Numbered circles link a drawing to its table. In the SVG, balloons are paper discs with a heavy ink ring, ink leader line and dot; on hover or focus the disc fills blue with white numerals, the leader turns blue and a blue tag appears. The parts table is ruled with a 2px ink border, a fill header band, 34px rows with hairline rules, the position number centred and bold; a hot row takes the blue wash and its number turns blue. Process notes and detail highlights use the same small balloon (24–26px) as a list marker, filling blue when hot. Screenshots carry a 58px ring letter at their top-right corner (detail A, B, C).

### Title Blocks
A grid of ruled cells (2px ink outer edges, 1px ink dividers), each with an 11px ink-3 field label above a 650-weight value. The name cell is uppercase, condensed 760. The sheet-1 block ends in a full-width blue "Get in touch" bar; the closing contact block is a large 4-column grid holding the h2, email with a copy action, links and a QR code. Smaller strips close every other sheet with sheet number and title.

### Exploded Isometric Drawing (signature)
Nine panels of a cabinet drawn in isometric, each one a worxmax app, with 3.4px ink edges, three-tone face shading, dashed joint lines coloured by role, and balloons. Hovering or focusing a balloon or its parts-table row highlights the same panel in both places: faces shift to a blue-tinted set and edges turn blue. A range slider under the drawing (accent blue) runs from exploded to assembled, where the worxmax wordmark forms; an aria-live note explains the current state.

### Motion
One authored moment: 650ms after load the assembled cabinet comes apart into its exploded view over 1.7s on an eased curve (`cubic-bezier(.16,1,.3,1)` family), and the slider tracks it. Panels translate along isometric axes; nothing bounces. All other motion is state response at .15–.25s (colour, fill, border), the detail-sheet dialog rising 26px over .45s, and a 1.6s blue flash on a jumped-to table row. Under reduced motion the drawing renders exploded and static, smooth scroll and the dialog animation are off, and the floor-plan video does not autoplay.

## Do's and Don'ts

### Do:
- **Do** put every sheet on paper (#fcfcfa) inside a 2px ink frame on the mat, and close it with a title-block strip.
- **Do** draw every stated number as a blue dimension line with arrowheads, not as a stat tile.
- **Do** place the view title under its heading or view, underlined in 2px ink, with the scale or note in ink-3.
- **Do** pair every status colour with its mark pattern and its word.
- **Do** link drawings and tables with numbered balloons, and highlight both sides together on hover and focus.
- **Do** use condensed Archivo (wdth 72–88) for lettering and normal width for prose, with tabular figures throughout.
- **Do** keep corners square; keep circles for balloons, marks and pins.
- **Do** show the reduced-motion state static and complete.

### Don't:
- **Don't** build card grids with rounded corners, dark tech-portfolio panels or cream editorial résumé layouts.
- **Don't** use blue for decoration, section tints or heading colour.
- **Don't** let teal or orange fill a button, background or heading, or carry text in their bright form.
- **Don't** add eyebrows or kickers above headings; the drawing's labels sit beneath.
- **Don't** add shadows to anything on the paper except pins over screenshots; no hard offset shadows.
- **Don't** add a second load animation or any bounce.
- **Don't** set read-in-lines text in condensed width or below 11px.
