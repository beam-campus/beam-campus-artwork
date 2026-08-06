# Typography

The style guide has named four typographic roles since it was written and linked
here for the detail. This directory did not exist, so three of the four have
never been decided and the one that was — the body sans — was decided in a
consuming repository instead of here.

This file closes the **monospace**, which is the one that was actually hurting,
and records the **body sans** that had been in production since the site's first
commit without anybody writing down what it was.

## The roles

| Role | Face | Status |
|------|------|--------|
| Display / headings | *undecided* | a serif or strong display face conveying academic heritage |
| Body text | **Hanken Grotesk** | **recorded here, 2026-08-07** — shipped since the site's first commit, identified from the binary |
| **Monospace** | **Fira Mono** | **decided here, 2026-08-07** |
| Accent (sparing) | *undecided* | a specimen face for presentation title slides |

## Monospace: Fira Mono

`FiraMono-Regular.woff2` · `FiraMono-Medium.woff2` · OFL 1.1 (`FiraMono-OFL.txt`)

Fetched from upstream `mozilla/Fira`, not from a font CDN. It is **self-hosted**
by whoever consumes it: a webfont served from a third party is a request every
visitor makes to somebody else, which is the one thing this project is most
careful about elsewhere.

### Why this one

**It is doing real work, not decoration.** `/research/workbench/dronex` is almost
entirely monospaced data — an island-by-drill matrix, scorelines, coverage rates,
tabular counters that change in place every second. Until now `--font-mono` was
the generic system stack, so every number on the public exhibit rendered in
whatever the visitor's operating system happened to supply and the page looked
materially different on a Mac, a Linux box and Windows.

The requirements that follow from that, in order:

1. **Legible at 10–12px.** Those matrices render small. Fira was drawn for
   Firefox OS on small cheap screens, which is exactly this problem.
2. **Disambiguated zero.** The exhibit prints 32-hex island identities and raid
   ids. A zero that can be read as an O is a bug in a fact.
3. **Tabular figures**, so a counter updating in place does not re-flow its row.
4. **Sits beside a grotesk without competing.** Hanken Grotesk is
   geometric-humanist; Fira is humanist and shares its open apertures.

**And the provenance is not incidental.** Fira was drawn by Erik Spiekermann and
Carrois Type Design in Berlin, commissioned by Mozilla, released under the OFL.
A commons that defines itself as European and non-extractive can pick a face
whose origin says the same thing without paying anything for the privilege.
That is a tiebreaker rather than the reason — the legibility argument stands on
its own — but it is a real one.

### What was considered and not chosen

- **JetBrains Mono** — excellent and the default reflex, which is the problem.
  It reads as a developer tool, and this is an exhibit.
- **IBM Plex Mono** — a strong technical family, but an IBM wordmark sitting
  under a commons that defines itself against Big Tech is an odd flag to fly.
- **Iosevka** — narrow enough to be tempting for dense tables, and too narrow to
  stay comfortable at the sizes this page actually uses.

## Consuming it

Copy both `.woff2` files and the licence into the consumer's static assets and
declare the face there. `beam-campus-net` does this in
`apps/beam_campus_web/assets/css/app.css`, beside the Hanken Grotesk
declaration.

⚠ **Ship the licence file with the fonts.** The OFL requires the copyright
notice and licence travel with the software, and a webfont in a `priv/static`
directory is a redistribution.
