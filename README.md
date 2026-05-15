# AI in Product Management (AIPM) — Microsite Demo

A static HTML/CSS demo of an internal microsite for the **AI in Product
Management** program. Single stylesheet, zero JavaScript, fully self-contained.

This is the **demo build** — the structural & visual reference that a later
agent will pick up to (a) retheme to the house design system and (b) port
into the org's static site generator.

## What's here

```
.
├── README.md                          this file
├── styles.css                         single stylesheet; all visual tokens in :root
├── index.html                         home page
├── changelog.html                     release-style changelog
├── tracks/
│   ├── tools-infrastructure.html      Track 01
│   ├── ai-fluency.html                Track 02
│   ├── context-augments.html          Track 03
│   ├── selection-recruiting.html      Track 04
│   ├── tracking-measurement.html      Track 05
│   └── future-of-product.html         Track 06
├── lobs/
│   ├── index.html                     "By Line of Business" roster table
│   └── card.html                      Card LOB hub (the worked example)
└── docs/
    ├── HANDOFF.md                     ★ start here — instructions for the next agent
    ├── TEMPLATE-REGIONS.md            inventory of region markers used in the HTML
    ├── ORIGINAL-DESIGN-SPEC.md        the spec that came with the design bundle
    └── DESIGN-CHAT-TRANSCRIPT.md      the user/designer conversation that produced this
```

## How to view

It's plain static HTML — open `index.html` in a browser, or serve the
directory:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

No build step, no dependencies.

## For the next agent picking this up

→ Read [`docs/HANDOFF.md`](docs/HANDOFF.md) first. It tells you exactly
what's been done, what's intentionally left undone, and the contract you
inherit (binding decisions, semantic class names, demotion rules, etc).

The two big jobs that remain:
1. **Retheme.** Swap design tokens in `:root` of `styles.css` to the
   house design system. Component class names are binding — don't rename them.
2. **Port to SSG.** Every HTML file is annotated with `TEMPLATE-REGION` and
   `PAGE-CONTENT` markers identifying which blocks become shared partials and
   which is the page-unique body. See `docs/TEMPLATE-REGIONS.md` for the
   inventory.

## Status

- ✅ All 9 pages render with consistent sidebar / topbar / footer
- ✅ All design tokens centralized in `styles.css :root`
- ✅ Every page annotated with template-region markers
- ✅ Reference docs (HANDOFF, TEMPLATE-REGIONS, original SPEC) in `docs/`
- ⚠️ Content is intentionally placeholder-heavy — every `<span class="tbd">TBD</span>`
  is a "fill me in" marker. `grep -rn 'tbd\|TBD\|Lead Name\|WIDE LOGO\|href="#"' .`
  is the content checklist.
- ⚠️ Logo is a dashed "WIDE LOGO" placeholder; replace with real asset.
- ⚠️ Wins/blockers buttons and Slack channel links all point at `#`;
  config in `_config.yml` when porting.
