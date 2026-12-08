---
version: beta-2
name: Kelvin Leandi - Portfolio v2, direction B ("Minimal but alive")
description: A monochrome portfolio that feels like a person. A grey canvas, near-black ink and no accent colour, but carried by a big black-and-white portrait, image-first project cards with illustrated covers, and very little text. The headline arrives in grey and resolves to sharp ink. Calm, plain, fast, and personal.
colors:
  canvas: "#EDEDED"
  surface: "#F7F7F7"
  paper: "#FFFFFF"
  line: "#D4D4D4"
  ink: "#0A0A0A"
  body: "#3A3A3A"
  muted: "#666666"
  fog: "#A3A3A3"
  tile-light: "#DCDCDC"
  tile-mid: "#C9C9C9"
  block: "#E6E6E6"
  invert: "#0A0A0A"
  on-invert: "#F2F2F2"
  on-invert-muted: "#A3A3A3"
  dark-canvas: "#121212"
  dark-surface: "#1A1A1A"
  dark-paper: "#222222"
  dark-line: "#2E2E2E"
  dark-ink: "#F2F2F2"
  dark-body: "#C8C8C8"
  dark-muted: "#8F8F8F"
  dark-fog: "#5C5C5C"
  dark-tile-light: "#262626"
  dark-tile-mid: "#303030"
  dark-block: "#333333"
typography:
  display-xl:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 76px
    fontWeight: 600
    lineHeight: 1.00
    letterSpacing: "-3px"
  display-lg:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: "-1.2px"
  card-title:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.30
    letterSpacing: "-0.4px"
  hello:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: "0px"
  lead:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: "-0.1px"
  body:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "-0.1px"
  small:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: "0px"
  caption:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: "0px"
  label:
    fontFamily: "Geist Mono, ui-monospace, monospace"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: "0.08em"
  figure:
    fontFamily: "Geist Mono, ui-monospace, monospace"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.00
    letterSpacing: "-1px"
rounded:
  sm: 6px
  md: 12px
  lg: 16px
  pill: 9999px
spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 40px
  xxl: 56px
  section: 112px
  section-mobile: 72px
components:
  page-shell:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body}"
  top-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    height: 64px
  hero-photo:
    backgroundColor: "{colors.tile-mid}"
    rounded: "{rounded.lg}"
  status-chip:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 10px 16px
  hero-headline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
  stat:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.figure}"
  work-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
  work-cover:
    backgroundColor: "{colors.tile-light}"
    rounded: "{rounded.lg}"
  also-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 0px 16px
  journey-node:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
  photo-mosaic:
    backgroundColor: "{colors.tile-mid}"
    rounded: "{rounded.md}"
  now-chip:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.body}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 8px 14px
  contact-block:
    backgroundColor: "{colors.invert}"
    textColor: "{colors.on-invert}"
    typography: "{typography.display-xl}"
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 0px 24px
  text-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
  hairline:
    backgroundColor: "{colors.line}"
    height: 1px
---

## Overview

This is the personal site of **Kelvin Leandi**: Computer Science student at BINUS University (semester 5), part-time maths and science tutor at HelpMate for elementary and junior high students, and from March 2027 an IT Business Analyst intern. He wants to be known as an **analyst who builds**: someone who looks at a messy situation, studies it until it makes sense, then builds or recommends the fix.

The readers are general: recruiters, potential clients, the tech community, friends and family. **The five-second test** is the brief:

> Within five seconds of landing, a stranger can say who Kelvin is, what kind of work he does, and what proves it.

**Direction B, "minimal but alive", was chosen on 2026-12-08** over direction A (a monochrome, text-led single page). Kelvin's verdict on A: too plain, too much text, and it did not feel like him. B keeps A's palette and calm, and fixes those three things:

| Problem with A | What B does |
|---|---|
| Too plain | A big black-and-white portrait leads the hero. Every project is an image-first card with a large illustrated cover. A live status chip and the headline reveal give the page a pulse. |
| Too much text | One line per project. Experience becomes a horizontal journey with a few words per step. No paragraphs on the home page except two sentences in About. No skills list. |
| Did not feel like him | It opens with "Hi, I'm Kelvin." A photo mosaic (MC, teaching, the Samsung stage), small personal chips (Mandopop), his own words about liking learning and quiet days, and a journey that ends in "Still being written". |

**Three words for the personality: calm, analytical, driven** (*tenang, menganalisis, pengejar*). Calm is space and a single soft motion. Analytical is numbers in mono and covers that show method (a schedule, a pipeline of tickers, hand landmarks). Driven is the open "Next" step on the journey.

**Key characteristics**

- **Grey canvas, black ink, no accent colour.** Black, white and grey are his colours. Emphasis comes from size, weight 600 and ink against grey.
- **Image first.** Pictures carry the page; text labels them. The portrait is the largest thing in the first viewport.
- **Illustrated covers, not screenshots.** Project covers are drawn in HTML and SVG from real facts about each project: crisp at any size, light to load, and they never leak private data. Real screenshots (with demo data) live inside case studies.
- **Photos in black and white** on the home page. Inside case studies, photos show in colour, because there they are evidence.
- **Numbers in mono.** Every rank, count and year is set in Geist Mono.
- **The headline resolves from grey to ink.** The one signature motion. The palette is the metaphor; the copy never explains it.
- **Plain language.** Facts, short sentences, no superlatives, no dashes in visible copy, no copy that explains the interface.
- **Fast.** Static, light, quick on a phone on 4G.

**What changes from v1 (the current tab app)**

- Five-tab shell with a side rail → one scrolling home page plus case-study pages.
- "AI & Computer Vision" positioning → analyst who builds, across three tracks.
- Slate and cobalt → monochrome. Plus Jakarta Sans → Geist and Geist Mono.
- Rotating blurred backdrop and music dock → removed. Music was decoration by his own words; Mandopop survives as one small chip.
- Self-rated skill levels → removed from the site. Projects are the evidence; the full toolkit lives in the CV.
- HelpMate system and the research paper → added as flagship work.
- "Open to internship" → removed. The upcoming IT Business Analyst internship is added, with the company name, only when it starts in March 2027.

## Colors

Text pairs are measured against `{colors.canvas}` (#EDEDED) unless noted.

- **Canvas** (#EDEDED): the page background.
- **Surface** (#F7F7F7): now chips. 5.4:1 for muted text.
- **Paper** (#FFFFFF): the status chip, the app window inside the HelpMate cover. Never a section background.
- **Line** (#D4D4D4): 1px borders, journey line, also-pills.
- **Ink** (#0A0A0A): headlines, titles, figures, links, primary button. 16.9:1.
- **Body** (#3A3A3A): paragraphs. 9.7:1.
- **Muted** (#666666): labels, captions, one-line descriptions. 4.9:1.
- **Fog** (#A3A3A3): transitional only (start of the headline reveal) and the dashed "Next" step. Never the resting colour of text a reader needs.
- **Tile Light** (#DCDCDC) and **Tile Mid** (#C9C9C9): backgrounds of covers, the portrait slot and mosaic tiles. Alternating them gives the grid rhythm without colour. Text on Tile Mid uses Body (7.3:1), never Muted.
- **Block** (#E6E6E6): neutral blocks inside the HelpMate cover illustration.
- **Invert** (#0A0A0A) with **On Invert** (#F2F2F2, 17:1) and **On Invert Muted** (#A3A3A3, 7.9:1): the research cover and the contact block, the two places the colours flip.

**Dark mode** follows the system setting, no toggle, using the `dark-*` tokens. Invert flips to light (#F2F2F2 fill, #121212 text) so the contact block and the research cover still stand apart. *Open question: keep dark mode, or ship light only?*

## Typography

**Geist** for reading, **Geist Mono** for labels and figures, both variable fonts from Google Fonts.

| Token | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|
| `display-xl` | 76px (44px below 640px) | 600 | 1.00 | -3px | Hero headline, "Let's talk." |
| `display-lg` | 40px (30px below 640px) | 600 | 1.10 | -1.2px | Section headings |
| `card-title` | 22px | 600 | 1.30 | -0.4px | Work card titles |
| `hello` | 20px | 400 | 1.40 | 0 | "Hi, I'm Kelvin." in muted |
| `lead` | 20px | 400 | 1.50 | -0.1px | The one line under the headline |
| `body` | 17px | 400 | 1.65 | -0.1px | About paragraph, case-study text |
| `small` | 15px | 400 | 1.50 | 0 | Work card one-liners |
| `caption` | 14px | 400 | 1.40 | 0 | Nav, buttons, chips, stat captions |
| `label` | 12px mono | 500 | 1.20 | 0.08em | Uppercase labels: card tracks, cover text |
| `figure` | 36px mono | 500 | 1.00 | -1px | Hero stats |

**Rules**

- 600 is the heaviest weight anywhere.
- Sentence case for headings. Uppercase only in `label`, in mono.
- Figures use `font-variant-numeric: tabular-nums`.
- Body stays 17px on mobile.

## Layout

**Structure**

```
/                       Home (single scroll)
/work/helpmate          Case study: HelpMate scheduling system
/work/indofinbert       Case study: the IndoFinBERT-BiLSTM research paper
GestiTalk               Links out to its own live site
```

**Home, top to bottom**

1. **Top bar** (64px): `Kelvin Leandi` left; `Work`, `About`, `Contact` and a filled `CV` pill right. On mobile: name and `CV` only.
2. **Hero** (must pass the five-second test at 390x844 and 1440x900):
   - Left: `{component.hero-photo}`, 4:5, up to 440px wide, black and white, with a `{component.status-chip}` overlapping its bottom-left corner ("Tutoring at HelpMate", with a pulsing dot).
   - Right: "Hi, I'm Kelvin." (`hello`, muted), the headline "I find clarity in the grey." (`display-xl`), one line "An analyst who builds. Computer Science at BINUS." (`lead`), the `Download CV` button and three text links (LinkedIn, GitHub, Email), then three `{component.stat}`s.
   - On mobile the photo stacks above the text at full width, cropped to 4:3 so the headline stays in the first screen. See Phone layout.
3. **Selected work**: heading plus a mono label (`REAL USERS · REAL DATA · LIVE APPS`), then three `{component.work-card}`s in a row (one column below 700px), then an `ALSO` row of `{component.also-pill}`s for smaller projects.
4. **The path so far**: six `{component.journey-node}`s on one horizontal line, wrapping on small screens. The last node is dashed: `NEXT · Still being written`.
5. **A bit about me**: `{component.photo-mosaic}` (three portrait tiles, the middle one offset 32px down) beside a two-sentence bio and up to three `{component.now-chip}`s.
6. **Contact**: `{component.contact-block}`, full bleed, with the sign-off and footer line inside it.

**Grid and widths**

- Content max width 1200px, centred, 24px gutters (16px below 400px).
- Sections are separated by 112px (72px below 768px).
- Base unit 4px; structure snaps to 4 / 8 / 12 / 16 / 24 / 40 / 56.
- No horizontal scroll at any width. Nothing important only on hover.

### Phone layout (below 640px, designed at 390x844)

The phone is where the five-second test is hardest, so it has its own rules. Mocked up as "B: phone, full scroll" on the canvas.

- **First screen (must fit above 844px, measured about 750px):** top bar with name and a filled `CV` pill; the portrait full width at 4:3 with the status chip inside its bottom-left corner; "Hi, I'm Kelvin." at 17px; the headline at 44px (two lines); the one line at 17px; a full-width 48px `Download CV` button; LinkedIn, GitHub and Email centred under it; then the three stats in a three-column row (figures 28px, captions 12px on two lines) under a hairline.
- **Top bar** drops the section links. The page is short enough to scroll.
- **Work cards** stack in one column, 40px apart, with **1:1 covers** instead of 4:5 so three cards do not become an endless scroll. Cover type scales down (tickers 56px, labels 10px). Card titles 20px.
- **Also pills** go full width, one per line, 44px tall, arrow on the right.
- **The path so far** turns vertical: a 1px line on the left, dots on the line, year and a few words beside each.
- **Photo mosaic** stays three across (about 107px wide each), middle tile 24px lower, captions shortened (`ON STAGE`, `TEACHING`, `SAMSUNG SFT`).
- **Section headings** 30px; sections 72px apart.
- **Contact:** "Let's talk." at 44px, email at 22px, footer lines stacked.
- Every tap target is at least 44px tall.

## Elevation & Depth

No shadows. Depth comes from tile tones, the paper chip on the photo, and the two inverted blocks. The only box-shadow on the site is the status dot's pulse ring. Focus ring: 2px ink outline at 2px offset on every interactive element.

## Shapes

| Token | Value | Use |
|---|---|---|
| `sm` | 6px | blocks inside cover illustrations |
| `md` | 12px | mosaic tiles |
| `lg` | 16px | hero photo, work covers |
| `pill` | 9999px | buttons, chips, also-pills |

**Images**: portrait 4:5, work covers 4:5, mosaic 3:4. Every image sits in a fixed-aspect wrapper with `object-cover`; all but the portrait load lazily. AVIF first, WebP fallback.

## Motion

| Token | Duration | Easing | Use |
|---|---|---|---|
| `motion.clarity` | 600ms | `cubic-bezier(0.16, 1, 0.3, 1)` | Headline grey-to-ink reveal |
| `motion.cover` | 400ms | `cubic-bezier(0.16, 1, 0.3, 1)` | Work cover scale on hover |
| `motion.hover` | 160ms | `ease-out` | Arrows, links, colour changes |
| `motion.pulse` | 1600ms loop | `ease-out` | Status dot ring |

- **Headline reveal, on load, once:** each word goes from fog with a 4px blur to ink, 50ms apart, under 700ms in total. Real text in the first paint.
- **Work cards on hover:** the cover's inner content scales to 1.03 inside its clipped frame; the title arrow moves 3px. On touch screens nothing depends on this.
- **Status dot:** a soft grey ring pulses outward every 1.6s. It is the only looping motion on the site.
- Nothing else animates in. No parallax, no scroll-triggered slides, no rotating backgrounds.
- **Reduced motion:** no reveal, no pulse, no scale.

## Components

**`hero-photo`** - The largest element in the first viewport. Black and white (`filter: grayscale(1)`), `{rounded.lg}`, 4:5. Must be a real photograph of Kelvin; until then, a Tile Mid slot with a person outline and the label `YOUR PHOTO`.

**`status-chip`** - Paper pill on the photo's bottom-left (16px inset). An 8px ink dot with the pulse, then one short fact in `caption`: what he is doing right now. Today "Tutoring at HelpMate"; from March 2027 "Analyst intern at [company]". Kept current or removed, never stale.

**`stat`** - `figure` in ink above a two-line `caption` in muted. Exactly three. Each must be a real, checkable number.

**`work-card`** - The whole card is one link. A 4:5 `{component.work-cover}`, then a track label (`label`, muted, for example `FULL-STACK · IN USER TESTING`), the title with an arrow (`card-title`; `↗` when it leaves the site), and one line in `small` muted. Nothing else: no chips, no paragraphs.

**`work-cover`** - Illustrated, built in HTML and SVG from the project's real facts, never from invented data:
- **HelpMate** (Tile Light): a paper app window cropped off the right and bottom edges, showing a week view with lesson blocks (Maths, Science) and a "Recap done" block. Generic labels only, no names.
- **Research paper** (Invert): `NEWS SENTIMENT → VOLATILITY` label, the three tickers stacked large in mono (BBCA, ANTM, BRPT), method pills (IndoFinBERT, BiLSTM, Granger).
- **GestiTalk** (Tile Mid): the 21-point hand-landmark skeleton drawn as lines and dots, labelled `BISINDO → TEXT AND SPEECH` and `21 LANDMARKS · REAL TIME`.
Tiles alternate light, dark and mid so the row has rhythm without colour.

**`also-pill`** - Outlined pill, 40px tall, project name plus a few words and an arrow. For TUBRIS and GestiTalk IoT.

**`journey-node`** - A 1px top line with an 11px dot sitting on it (outlined; filled ink for the one biggest milestone, the Samsung award), a mono year, and two to six words in ink. The final node uses a dashed line and dot in fog.

**`photo-mosaic`** - Three 3:4 tiles, black and white, each with a tiny mono caption in the bottom-left (`ON STAGE, MC`, `TEACHING`, `SAMSUNG SFT 2025`). The middle tile sits 32px lower. Photos showing students must be ones the bimbel and parents are fine with publishing, or left out.

**`now-chip`** - Surface pill: a mono label (`LISTENING`, `LEARNING`, `TEACHING`) and a value. Three at most.

**`contact-block`** - Full-bleed invert. "Let's talk." in `display-xl`, the email large (28px), social links, then a hairline and the footer: "A human who learns and works to enjoy life." on the left, year and name on the right.

**`button-primary`** - Ink fill, canvas text, pill, 48px tall in the hero, 40px in the top bar. One per viewport.

**`text-link`** - Ink, underlined at rest when it sits in a row of links, so links are findable without colour.

## Case-study template

Both flagship pages share one skeleton. Unlike the home page, case studies can hold more text, but every section stays short. Each page ends with links back to Work and to the next case study.

1. **Header:** track label, title (`display-lg`), one `lead` sentence, then a mono facts table: Role, Timeline, Team, Stack, Status, Link. The project's cover from the home page sits at the top, wide.
2. **The problem.**
3. **How I approached it:** the analysis, with one simple monochrome diagram.
4. **What I built or found:** captioned images (colour) or one chart.
5. **Results:** real numbers in `figure`. Unknown numbers are named as "being measured", never invented.
6. **What I learned and what is next.**

### `/work/helpmate`

The story is **"I was one of the users, I noticed the problem, I analysed what everyone needed, I convinced the owner, and I built it."** Business analysis from start to finish.

- **Problem:** tutors filled teaching recaps by hand in Google Sheets: slow, error-prone, hard to schedule from. Kelvin was one of those tutors.
- **Approach:** pitched it to the owner, then mapped three roles. Students see their schedule. Tutors see their schedule and record what they taught. The admin creates and manages the schedule. Show a three-column role diagram and a before/after flow.
- **Built:** a custom system shaped around how the bimbel already works, rather than making the bimbel adapt. Stack: *(confirm: Next.js, Node and Express, PostgreSQL, Prisma)*.
- **Results:** in user testing with about 20 students and tutors and 1 admin *(confirm)*. Measure now, before launch: minutes per recap before and after, recap errors per month, sessions scheduled through the system.
- **Learned:** custom means many revisions, and each round of feedback changed the product.

**Showing private work safely:** no real names, schedules or contact details. Screenshots from a demo account with fake data, or blurred before export. Link only to the public landing page. Ask the owner's permission to name HelpMate and show screenshots. The requirement notes in Obsidian feed section 3; summarise, never paste.

### `/work/indofinbert`

**Title:** *IndoFinBERT-BiLSTM for Stock Volatility Prediction: A Case Study on BBCA, ANTM, and BRPT Using Massive Financial News Sentiment*

- **Question:** does financial news sentiment move Indonesian stock prices, and can it help predict volatility?
- **Data:** news scraped from Indonesian portals and labelled for sentiment; prices for BBCA, ANTM, BRPT. *(Fill in: article count, portals, date range.)*
- **Method:** Granger causality; IndoFinBERT sentiment; BiLSTM volatility prediction.
- **Findings:** *(fill in real results)*.
- **One chart:** sentiment and volatility over time for one stock, two monochrome lines, direct labels.
- **Role and status:** *(fill in Kelvin's part, venue or status, PDF or DOI, repository.)*

## Content

Copy is in English, matching the CV and his plan to work abroad. All copy lives in `src/data/`.

**Hero**

```
Hi, I'm Kelvin.
I find clarity in the grey.
An analyst who builds. Computer Science at BINUS.

[Download CV]  LinkedIn  GitHub  Email

3rd    Samsung Solve For Tomorrow 2025
~20    People using a system I built
[N]k   News articles analysed

Status chip: Tutoring at HelpMate
```

**Work cards**

| Track label | Title | One line |
|---|---|---|
| FULL-STACK · IN USER TESTING | HelpMate scheduling system → | From my own pain as a tutor to a tool the bimbel uses. |
| DATA & RESEARCH · PAPER | Does the news move stocks? → | Scraped, labelled and modelled Indonesian financial news. |
| AI & COMPUTER VISION · LIVE APP | GestiTalk ↗ | Reads sign language through a phone camera. 3rd nationally. |

**Also:** TUBRIS, TB detection on X-rays ↗ · GestiTalk IoT, on Arduino →

**The path so far:** 2021 Coding starts in Belitung Timur · 2024 Computer Science at BINUS · 2025 Tutor at HelpMate, Freshmen Leader · 2025 3rd place, Samsung Solve For Tomorrow (filled dot) · 2026 MC for Bunga Rampai, KMBD BINUS · NEXT Still being written. From March 2027, the internship takes the place before NEXT.

**A bit about me:** "From Belitung Timur, studying at BINUS. I like learning new things, quiet days, and figuring out what is really going on." Chips: `LISTENING` Mandopop · `LEARNING` *(fill in)* · `TEACHING` Maths and science.

**Contact:** "Let's talk." · *(public email)* · LinkedIn, GitHub, Instagram · "A human who learns and works to enjoy life."

**Not on the home page any more:** the detailed experience list, the skills list, the separate achievements section. The journey and the stats carry their shape; the detail lives in the CV and on LinkedIn.

## Performance

- Lighthouse 95 or above on mobile in all four categories.
- LCP under 1.5s on a mid-range phone on 4G. The headline is text and must not wait for JavaScript; the portrait is preloaded and under 80KB.
- Home page JavaScript under 100KB gzipped. The reveal and pulse are CSS; no animation library.
- Covers are HTML and SVG, so the work section costs almost no image weight.
- Two font files (Geist, Geist Mono), variable, Latin subset, preloaded, `font-display: swap`.
- Mosaic and case-study photos under 150KB each, AVIF first.

## Tech notes

- Stay on React, Vite and Tailwind on Vercel, `lucide-react` for icons.
- Add `react-router` for the case-study pages, with a Vercel rewrite so deep links load directly.
- Tokens go into `tailwind.config.js` from this file. The system changes here first, then the code.
- Domain: `kelvinleandi.dev` or `kelvinleandi.id`. Point it at the existing Vercel project and redirect the `vercel.app` address. Check registrar requirements first (`.id` may ask for identity documents).
- Meta: title "Kelvin Leandi", a one-sentence description, a monochrome Open Graph image with the headline and portrait.

## Do's and Don'ts

**Do**

- Pass the five-second test on a phone before calling the hero done.
- Let images lead and text label them.
- Draw covers from real facts about each project.
- Keep the status chip true today.
- Use mono for every figure and date.
- Keep copy in `src/data/` and layout in components.
- Run `npm run lint` and `npm run build` before calling a change done.

**Don't**

- Don't add an accent colour, gradients, glass, glows or shadows (the status pulse is the one exception).
- Don't add paragraphs to the home page. If a card needs a second line, the first line is wrong.
- Don't put invented data in a cover (no fake charts, no fake names).
- Don't add looping motion beyond the status dot.
- Don't explain the grey metaphor in copy.
- Don't show private HelpMate data or photos of students without permission.
- Don't use self-rated skill levels, bars or percentages.
- Don't use em-dashes or en-dashes in visible copy. Date ranges are "Since 2024" or "2021-2024".
- Don't write copy that explains the interface.
- Don't use passionate, ninja, guru, rockstar, or any adjective a stranger could not check.

## Open questions

1. **Photos:** which portrait for the hero, and which three for the mosaic. They come from the repo's `src/assets` when coding starts.
2. **Paper:** venue or status, link, article count, date range, key results, Kelvin's part.
3. **HelpMate:** owner's permission to name it and show screenshots; exact user numbers; stack; landing page URL; whether a demo account with fake data is possible.
4. **Email** to show publicly.
5. **Dark mode:** keep (follows the system) or light only?
6. **Now chips:** what goes under `LEARNING`.
7. **Domain:** `.dev` or `.id`.
8. **Phone layout of B:** mocked up on 2026-12-08 (see Phone layout). Confirm it with the real portrait in place, since the photo's crop decides how the first screen feels.
