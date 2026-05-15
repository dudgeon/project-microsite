# AIPM Microsite — Handoff to the Next Agent

You are the agent picking this demo up. This document tells you what the
demo IS, what's BINDING, what's PLACEHOLDER, and the two big jobs you have
to do next.

> **Read this whole file before touching anything.** It will save you from
> reintroducing things the user explicitly asked to remove (the most common
> failure mode here).

---

## 1. What you've inherited

A static, no-JS, single-stylesheet microsite for an internal program called
**AI in Product Management (AIPM)**. Nine pages:

| Path                              | Page                          | Layout    |
|-----------------------------------|-------------------------------|-----------|
| `/index.html`                     | Home                          | `home`    |
| `/tracks/tools-infrastructure.html` | Track 01                    | `track`   |
| `/tracks/ai-fluency.html`         | Track 02                      | `track`   |
| `/tracks/context-augments.html`   | Track 03                      | `track`   |
| `/tracks/selection-recruiting.html` | Track 04                    | `track`   |
| `/tracks/tracking-measurement.html` | Track 05                    | `track`   |
| `/tracks/future-of-product.html`  | Track 06                      | `track`   |
| `/lobs/index.html`                | All-LOBs roster table         | `default` |
| `/lobs/card.html`                 | Card LOB hub (worked example) | `lob`     |
| `/changelog.html`                 | Release-style changelog       | `changelog` |

The site is **SSG-agnostic on purpose** — no Liquid, no Hugo shortcodes, no
JSX. It's plain HTML/CSS that any static site generator can absorb.

Every HTML file is annotated with HTML comments identifying template
regions; see [`TEMPLATE-REGIONS.md`](TEMPLATE-REGIONS.md) for the full
inventory.

---

## 2. Your two big jobs

### Job A — Retheme to the house design system

All visual tokens live in **one** `:root` block at the top of `styles.css`.
Retheming is a TOKEN SWAP, not a CSS rewrite.

The token-by-token remapping table is in
[`ORIGINAL-DESIGN-SPEC.md`](ORIGINAL-DESIGN-SPEC.md) §5.1. The important
rules:

| Token                 | Demo value      | What to change it to                          |
|-----------------------|-----------------|-----------------------------------------------|
| `--font-sans`         | Arial stack     | House sans-serif stack                        |
| `--color-accent`      | `#2563eb` blue  | House primary                                 |
| `--color-accent-bg`   | `#eff5ff`       | A 6–8% tint of the house primary              |
| `--color-bg-subtle`   | `#f7f8fa`       | House "card surface" gray                     |
| `--color-border`      | `#e3e6ec`       | House "1px hairline" gray                     |
| `--color-text`        | `#151921`       | House body text                               |
| `--color-text-muted`  | `#5a6473`       | House secondary text                          |
| `--radius-*`          | 4 / 6 / 10 / 14 | House radii (semantic names; keep)            |
| `--space-*`           | 4–72px scale    | House spacing scale (semantic names; keep)    |

#### Things NOT to change

* **Semantic class names.** `.subtrack`, `.lead-block`, `.release`, `.share`,
  `.b-track`, `.channel`, `.track-card`, `.table__lob`, `.tbd`,
  `.avatar--{color}`, `.badge--{variant}`. These are the contract between
  this HTML and any future restyle.
* **Six avatar color variants** (`blue/violet/green/amber/rose/teal`). Kept
  as a deterministic palette to distinguish people. Remap colors to house
  palette if they clash, but keep six options.
* **The `.tbd` chip.** Either keep its loud styling or hide it with a `--prod`
  build flag — but don't repurpose the class.
* **The 4:1 logo aspect ratio.** Drop in a wider/narrower real logo by
  changing one `aspect-ratio` rule on `.brand-logo` in `styles.css`.

### Job B — Port into the org's static site generator

The original design spec was written for Jekyll, but nothing here is
Jekyll-specific. The same mechanical port works for Hugo, Eleventy, or
Astro static export.

The 10-step conversion plan is in
[`ORIGINAL-DESIGN-SPEC.md`](ORIGINAL-DESIGN-SPEC.md) §4. Summary of the
mechanical work:

1. **Extract the sidebar** into a single partial — every page has it
   byte-identical except the `is-active` link. The HTML now carries
   `<!-- TEMPLATE-REGION START: sidebar -->` markers so you can grep for it.
2. **Extract the topbar** the same way (crumbs change per page, shell is shared).
3. **Extract the footer** the same way (left-side caption changes; only the
   home footer surfaces the changelog link).
4. **Extract `.share` banner** as a parameterized partial that takes
   (title, body, win_label?, blocker_label?) and reads
   `site.links.wins` / `site.links.blockers` from `_config.yml`.
5. **Move sidebar nav data** to `_data/nav.yml` so adding a 7th track,
   a new LOB, or a new program-content item is a data edit, not an HTML edit.
6. **Convert tracks/lobs/releases to collections** with these permalinks:
   `/tracks/:slug/`, `/lobs/:slug/`, `/changelog/`.
7. **Replace the placeholder logo SVG** with `<img src="/assets/img/logo.svg">`.
8. **Decide on search** — the topbar `.search` box is decorative. Either
   remove it or wire to the org's search backend.

The page-by-page mapping table (mockup → SSG target) is in
[`ORIGINAL-DESIGN-SPEC.md`](ORIGINAL-DESIGN-SPEC.md) §10.

---

## 3. Binding decisions (do not re-litigate)

These were settled during the design conversation. Re-introducing any of them
will produce design regressions:

1. **Direction A only.** An earlier draft had a side-by-side "Direction A vs
   B" compare view and a `home-b.html` alternate. Both were deleted on the
   user's request. Don't bring them back.
2. **Six tracks** (not five). Track 06 (Future of the Product) was added
   late; the home grid is intentionally `3x2`, not `5+1`.
3. **Changelog is DEMOTED.** This is the most-violated rule when agents pick
   it up. The user specifically asked for:
   * **No** changelog link in the top-of-sidebar nav.
   * **No** "Recent updates" section on the home page.
   * **No** `v1.x` version stamp in the sidebar branding or page headers.
   * **No** "Current release" line in the home meta.
   * **No** "we ship the program like software / we version the program"
     rhetoric on the changelog page itself.
   * The home **footer** is the only entry point.
4. **Wide logo placeholder is 4:1.** Sidebar brand area enforces aspect-ratio
   4/1 with `max-height: 56px`. The placeholder SVG says "WIDE LOGO" — swap
   the inline SVG for a real `<img>` once you have one.
5. **Wins/blockers are a SHARED CTA, not a backend.** Stay as link-outs.
   Configure URLs in `_config.yml`; do not build an intake form here.
6. **TBD chip is intentional.** It's a visible "fill this in" marker so
   nothing slips into production with placeholder content.

---

## 4. Wins / blockers configuration

The "Submit a win" / "Report a blocker" buttons appear on home, every track
page, the LOB index, and each LOB hub. They all currently point to `href="#"`.
Don't hardcode real URLs in each HTML file — instead, in the SSG port:

```yaml
# _config.yml
links:
  wins:     "https://forms.example.com/aipm-wins"      # TBD
  blockers: "https://forms.example.com/aipm-blockers"  # TBD
```

…and have `_includes/share-cta.html` read `site.links.wins` /
`site.links.blockers`. Open in new tab: `target="_blank" rel="noopener"`.

---

## 5. Track-page anatomy (canonical)

All six track pages share this exact structure. When you build
`_layouts/track.html`, it must produce:

```
1. page-header
   - eyebrow:  "Track NN"            <span class="page-header__eyebrow">Track 01</span>
   - h1:       track title           <h1>Tools & Infrastructure</h1>
   - lede:     one-paragraph mission <p class="page-header__lede">…</p>

2. lead-block                        <-- include `lead-block.html`
   - avatar XL (color-coded)         <div class="avatar avatar--xl avatar--blue">JD</div>
   - h2 lead name
   - lead role
   - lead bio (≤60ch)

3. "Sub-tracks & teams" section
   - .stack-3 of N .subtrack cards   <-- include `subtrack.html` per item
     each .subtrack has:
       - title (+ optional tbd-scope chip)
       - POC label
       - .subtrack__poc: avatar SM + name
       - .badge (Active / Live / Forming)
       - .subtrack__activities ul

4. "Related Slack channels" section
   - .channels of channel pills      <-- include `channel.html` per item

5. share-cta (per-track copy)
6. footer (track caption)
```

Per-track frontmatter shape (see SPEC §3 for full schema):
```yaml
slug: tools-infrastructure
num: "01"
title: "Tools & Infrastructure"
lead: { name: "", role: "Track Lead", initials: "JD", color: "blue", bio: "…" }
lede: "…"
subtracks:
  - name: "PM AI Toolkit"
    poc: { initials: "AB", color: "blue", name: "" }
    badge: { label: "Active", variant: "accent" }
    activities: ["…", "…", "…"]
  - …
channels: [aipm-tooling, aipm-general, aipm-announcements]
```

---

## 6. LOB-page anatomy (status-conditional)

The Card page (`lobs/card.html`) is the **live** worked example. Bank, Wealth,
Commercial, Auto, Home-Lending are **setup** (stubs).

`_layouts/lob.html` must branch on `lob.status`:

| status  | What to render                                                    |
|---------|-------------------------------------------------------------------|
| `live`  | Full page: page-header + lead-block + sub-teams + resources grid + recent activity + channels + share-cta + footer |
| `setup` | Minimal: page-header + lead-block (POC=TBD) + share-cta + footer  |

The `/lobs/` index table iterates `site.lobs` regardless of status — both
live and setup LOBs appear in the roster.

---

## 7. Sidebar contract

The sidebar groups (in order — DO NOT alphabetize):

1. **(unlabeled)** — Home
2. **Tracks** — 01 → 06 in numeric order
3. **Program** — Recruiting / Communications / Special Projects
4. **By Line of Business** — All LOBs / Card / Bank `tbd` / Wealth `tbd` / Commercial `tbd`
5. **Share with us** — Submit a win / Report a blocker

When porting:
* Drive group order and item order from `_data/nav.yml` (explicit), not from
  globbing collections (alphabetical).
* Each page sets a `nav_key`; the sidebar include adds `is-active` to the
  matching link.
* LOBs with `status: setup` should render the `<span class="tbd">TBD</span>`
  chip until flipped to `status: live`.

---

## 8. Acceptance criteria (when is the port "done")

From the original SPEC §8:

1. All 9 pages render under the SSG with **identical structure and class names**.
2. Adding a new LOB requires **only** adding one file under `_lobs/`.
3. Adding a new release requires **only** adding one file under `_releases/`.
4. Adding a new track requires (a) one file under `_tracks/` and (b) one entry
   in `_data/nav.yml`.
5. Sidebar markup lives in exactly one place.
6. Design tokens live in exactly one place.
7. Wins/blockers and Slack URLs are configurable, not hardcoded.
8. Changelog demotion holds (see §3.3 above).
9. "WIDE LOGO" placeholder is replaced with a real asset, OR the placeholder
   remains and is documented as a known TODO.
10. Build succeeds with no warnings; site is deployable as static files.

---

## 9. Content TODO checklist (after the SSG port)

```sh
grep -rn 'tbd\|TBD\|Lead Name\|WIDE LOGO\|href="#"' .
```

That single grep is the content-completion punch-list:

| Pattern                          | What it is                          | Source of truth          |
|----------------------------------|-------------------------------------|--------------------------|
| `<span class="tbd">TBD</span>`   | Inline "fill this in" chip          | Inline; remove when filled |
| `Lead Name`                      | Track lead name                     | `_tracks/<slug>.md`      |
| `POC` (standalone label)         | Point-of-contact name               | `_tracks/<slug>.md`, `_lobs/<slug>.md`, `_data/program.yml` |
| `JD/MR/AP/LK/SC/FP`              | Track lead initials                 | `_tracks/<slug>.md`      |
| `AB/CD/EF/…`                     | Subtrack POC initials               | `_tracks/<slug>.md`      |
| `WIDE LOGO` (inline SVG)         | Logo placeholder                    | `/assets/img/logo.svg`   |
| `href="#"`                       | Slack URLs, wins/blockers forms     | `_config.yml: links`, `_data/channels.yml` |

---

## 10. Out of scope for the next agent

Don't try to solve these — flag for a follow-up:

* Real wins/blockers intake (Google Form / Slack Workflow / ServiceNow).
* Topbar search (decorative; remove or wire to org search).
* Authentication / SSO.
* Mobile sidebar (drawer / hamburger). Site is desktop-first by design.
* Analytics.
* Real photos for track leads. The `.avatar` component is built for initials;
  swap-in for `<img>` later by editing the avatar include.

---

## 11. Files & cross-references

* [`README.md`](../README.md) — quick orientation
* [`docs/TEMPLATE-REGIONS.md`](TEMPLATE-REGIONS.md) — inventory of region markers
* [`docs/ORIGINAL-DESIGN-SPEC.md`](ORIGINAL-DESIGN-SPEC.md) — the design-handoff spec (token tables, conversion plan, file-by-file map)
* [`docs/DESIGN-CHAT-TRANSCRIPT.md`](DESIGN-CHAT-TRANSCRIPT.md) — the user/designer conversation that produced this design (read for context on user intent and the binding decisions)
