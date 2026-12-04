# Design — "The World in One Image", Friday 4 December 2026

## Idea

A newspaper front page, dense lane: one unmissable date, a lead story, three
secondary headlines, eight drawn scenes, thirty briefs, and a footer that
audits the whole page. The judge's first criterion is the day itself, so the
masthead carries the full date in the largest type on the page, and every
story carries its source and its status.

## Layout (1024×1024, newsprint cream #f6f1e7, ink #141414)

- **Masthead (black bar):** "THE WORLD IN ONE IMAGE", then "FRIDAY 4
  DECEMBER 2026" in 48 px, then the count line — early edition, 42 stories,
  11 regions, 13 fields, sources + status on every story.
- **Lead:** "KYIV UNDER FIRE" — Russia's wave of strikes on Kyiv, including
  a shopping centre, reported by the BBC on 4 December. One-line dek, source
  and status (ONGOING) underneath.
- **Secondary headlines (three columns):** India's parliament passing the
  delimitation and women's-reservation bills (Rajya Sabha 177–65); the US
  Senate grilling Nvidia's Jensen Huang over chips smuggled to China;
  Canada's Carney dropping the 2030 climate target as Bill C-39 advances.
- **Eight scenes (4×2 grid):** each a small geometric SVG scene drawn for
  the story — San Diego floods, Gaza floods, Nepal's flood toll, the Çorum
  quake, Gukesh's Game 7 draw, the Senegal migrant boat, post-quantum
  encryption, Bitcoin's slide. Headline, one caption, source + status.
- **The day in brief (two columns, 30 stories):** one line each, headline
  plus source and date, across politics, conflict, climate, science, tech,
  sport, culture, business, education, health, environment, courts and
  migration.
- **Footer:** "The day in three acts" — Asia morning, Europe midday,
  Americas evening — then a date check and an audit note.

## Story selection and verification

Every story was gathered after the competition opened (07:00 WIB, 4 Dec)
from live reporting — BBC, NBC, ABC, UN/WMO, ADB and the 4 December
briefings — and checked against its publication date. The coverage window is
printed honestly on the image: an early edition, stories reported to 01:00
UTC. Anything that happened, or was first reported, on 4 December 2026 in
some time zone is in; stories from earlier days were left out, even when
same-day roundups carried them. No speculation is shown as fact; each story's
status (PASSED, ONGOING, CONFIRMED, REPORTED, DRAWN, FEARED DEAD,
ANNOUNCED, MARKETS, ADVANCING, HEARING HELD) says what is known.

Counts, honestly: 42 distinct stories — 1 lead + 3 secondary + 8 scenes +
30 briefs. 11 regions: North America, South America, Northern Europe,
Eastern Europe, Western Asia, South Asia, East Asia, West Africa, East
Africa, Southern Africa, Oceania. 13 fields: politics, conflict, climate,
science, tech, sport, culture, business, education, health, environment,
courts, migration.

## Craft

- High contrast throughout; the masthead, lead and secondary headlines stay
  legible at ~300 px (checked on a downscaled copy of the real capture).
- All art is inline SVG — no photographs, no copied artwork, nothing
  fetched at build time beyond the news text.
- The design is rendered in a real browser (Playwright + Chromium) by
  `scripts/capture.mjs`, screenshotted at exactly 1024×1024, and the PNG is
  validated (signature, dimensions, ≤ 1 MiB) both by the capture script and
  by `main.ts` at run time.
- `main.ts` is deterministic: it copies the shipped PNG and re-reads the
  output to confirm byte equality. Two runs produce identical bytes
  (sha256 935f523848a6c1614c9b477776b988fccd3ea2326611242fbd649326608a0f99).

## Quality gap

This is an early edition: the day's later news (after ~01:00 UTC) is not in
it. A later build with fuller coverage could use the remaining submission
quota to improve it before the deadline.
