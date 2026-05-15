# AIPM Microsite — Handoff Spec

**Goal.** Turn the static HTML mockup in this project into a static site generator (SSG) project — Jekyll preferred, but nothing in the mockup is Jekyll-specific, so Hugo / Eleventy / Astro static-export are all fine.

**Audience.** An engineering agent (or a human + agent pair) picking this up. You should be able to follow this end-to-end without further design conversations.

**Non-goals.**
- Don't redesign the layout. Information architecture, page anatomy, and semantic class names are binding.
- Don't ship dynamic backends. Wins/blockers intake stays as link-outs (Google Form, Slack Workflow, ServiceNow — whatever the org standardizes on); the agent should make those configurable, not implement them.

---

## 1. What's in this project

```
.
├── styles.css                          # All design tokens + components (the only stylesheet)
├── index.html                          # Home page (canonical, "Direction A")
├── changelog.html                      # Release-notes-style changelog
├── tracks/
│   ├── tools-infrastructure.html       # Track 01
│   ├── ai-fluency.html                 # Track 02
│   ├── context-augments.html           # Track 03
│   ├── selection-recruiting.html       # Track 04
│   ├── tracking-measurement.html       # Track 05
│   └── future-of-product.html          # Track 06
├── lobs/
│   ├── index.html                      # All-LOBs table view
│   └── card.html                       # Per-LOB hub template (Card is the worked example)
└── SPEC.md                             # This file
```

Every page shares the same `<aside class="sidebar">` block (duplicated by hand — this is the **first thing** to extract into an include) and the same `<link rel="stylesheet" href="styles.css">`.

---

## 2. Information architecture (binding)

| Route                                    | Page type    | Source of truth          |
|------------------------------------------|--------------|--------------------------|
| `/`                                      | Home         | Mixed; mostly data       |
| `/tracks/<slug>/`                        | Track        | `_tracks/<slug>.md`      |
| `/lobs/`                                 | LOB index    | `_lobs` collection       |
| `/lobs/<slug>/`                          | LOB hub      | `_lobs/<slug>.md`        |
| `/changelog/`                            | Changelog    | `_releases` collection   |
| `/wins/`                                 | (link-out)   | `_config.yml: links.wins`    |
| `/blockers/`                             | (link-out)   | `_config.yml: links.blockers`|

**Permalinks must preserve these paths.** Internal links across pages assume them. In Jekyll: set `permalink: /tracks/:slug/` on the `_tracks` collection, and so on. Don't introduce date prefixes.

Sidebar order is explicit (not alphabetical) — keep it driven by `_data/nav.yml`, not by globbing.

---

## 3. Target structure (Jekyll-shaped)

```
.
├── _config.yml
├── _data/
│   ├── nav.yml              # Sidebar groups and order
│   ├── tracks.yml           # Track metadata (color, initials, lead)  ── OR put in collection front-matter
│   ├── lobs.yml             # Same — OR put in collection front-matter
│   ├── program.yml          # Program content cards (Recruiting, Comms, Special Projects)
│   ├── channels.yml         # Slack channel directory
│   └── lobs_table.yml       # Rows for the /lobs/ index table
├── _includes/
│   ├── sidebar.html
│   ├── topbar.html          # Breadcrumbs + search
│   ├── footer.html
│   ├── share-cta.html       # Wins/blockers banner (parameterized)
│   ├── lead-block.html      # Track lead hero
│   ├── subtrack.html        # One subtrack card
│   ├── channel.html         # One Slack channel pill
│   ├── release.html         # One changelog entry
│   ├── lob-row.html         # One row in the LOB index table
│   ├── track-card.html      # Home page track card
│   └── avatar.html          # Initials avatar w/ color variant
├── _layouts/
│   ├── default.html         # html shell, sidebar, topbar, footer
│   ├── home.html            # Extends default
│   ├── track.html           # Extends default; renders lead-block + subtracks + channels + share-cta
│   ├── lob.html             # Extends default; renders subteams + resources + recent activity + channels
│   └── changelog.html       # Extends default; iterates _releases
├── _tracks/
│   ├── tools-infrastructure.md
│   ├── ai-fluency.md
│   ├── context-augments.md
│   ├── selection-recruiting.md
│   ├── tracking-measurement.md
│   └── future-of-product.md
├── _lobs/
│   ├── card.md              # Worked example
│   ├── bank.md              # Stub (status: setup)
│   ├── wealth.md            # Stub
│   ├── commercial.md        # Stub
│   ├── auto.md              # Stub
│   └── home-lending.md      # Stub
├── _releases/
│   ├── 2026-05-12-v1.6.0.md
│   ├── 2026-05-05-v1.5.2.md
│   └── ... (etc.)
├── assets/
│   ├── css/styles.scss      # Imports _tokens, _base, _components — or keep styles.css as-is
│   └── img/logo.svg         # Real logo, replaces the placeholder
├── index.html               # Uses layout: home
├── changelog.html           # Uses layout: changelog
├── lobs.html                # Uses layout: default; renders LOB index table from _lobs
└── 404.html
```

Hugo / Eleventy equivalent is a 1:1 rename — layouts → templates, includes → partials, collections → content folders, `_data/*.yml` → `data/*.yml`.

---

## 4. Conversion plan, step by step

### Step 1 — Extract the sidebar

Every page contains an identical `<aside class="sidebar">…</aside>`. Pull it into `_includes/sidebar.html`. The only thing that varies per page is which `<a class="sidebar__link">` has the `is-active` class.

The recommended approach is to drive active-state from a page variable, e.g.:

```liquid
{% include sidebar.html active=page.nav_key %}
```

Where each page's front matter sets `nav_key: home | track-<slug> | lob-index | lob-<slug> | changelog`.

Then inside `_includes/sidebar.html`, on each link:

```liquid
<a class="sidebar__link {% if include.active == 'home' %}is-active{% endif %}" href="/">Home</a>
```

For the Tracks group, iterate `site.data.nav.tracks` so adding a 7th track only requires editing data.

### Step 2 — Move sidebar data to `_data/nav.yml`

```yaml
# _data/nav.yml
tracks:
  - { slug: tools-infrastructure, num: "01", title: "Tools & Infrastructure" }
  - { slug: ai-fluency,           num: "02", title: "AI Fluency" }
  - { slug: context-augments,     num: "03", title: "Context & Augments" }
  - { slug: selection-recruiting, num: "04", title: "Selection & Recruiting" }
  - { slug: tracking-measurement, num: "05", title: "Tracking & Measurement" }
  - { slug: future-of-product,    num: "06", title: "Future of the Product" }

program:
  - { id: recruiting,       label: "Recruiting" }
  - { id: communications,   label: "Communications" }
  - { id: special-projects, label: "Special Projects" }

lobs:
  # Surfaced in sidebar — abbreviated. Full LOB data lives in _lobs/<slug>.md
  - { slug: card,        label: "Card",       status: live   }
  - { slug: bank,        label: "Bank",       status: setup  }
  - { slug: wealth,      label: "Wealth",     status: setup  }
  - { slug: commercial,  label: "Commercial", status: setup  }
```

`status: setup` should render the `<span class="tbd">TBD</span>` chip next to the label until flipped to `live`.

### Step 3 — Convert tracks to a collection

In `_config.yml`:

```yaml
collections:
  tracks:
    output: true
    permalink: /tracks/:path/
  lobs:
    output: true
    permalink: /lobs/:path/
  releases:
    output: true
    permalink: /changelog/#:path
defaults:
  - scope: { path: "", type: "tracks"   }
    values: { layout: "track",     nav_key: "track" }
  - scope: { path: "", type: "lobs"     }
    values: { layout: "lob",       nav_key: "lob"   }
  - scope: { path: "", type: "releases" }
    values: { layout: null                          }
```

A track file (`_tracks/tools-infrastructure.md`) looks like:

```yaml
---
slug: tools-infrastructure
num: "01"
title: "Tools & Infrastructure"
lead:
  name: ""             # TBD — fill in
  role: "Track Lead"
  initials: "JD"       # used for avatar
  color: "blue"        # one of: blue, violet, green, amber, rose, teal
  bio: "Oversees vendor selection, internal tool development, and the day-to-day infrastructure PMs use to work with AI."
lede: "The AI tooling, evaluation harnesses, and shared workspaces PMs rely on day-to-day."
subtracks:
  - name: "PM AI Toolkit"
    poc: { initials: "AB", color: "blue", name: "" }
    activities:
      - "Centralized rollout of vetted assistants and workspace defaults"
      - "LOB-specific onboarding flows"
      - "Quarterly tool review and deprecation list"
  - name: "Evaluation Platform"
    poc: { initials: "CD", color: "violet", name: "" }
    activities: [ ... ]
  - name: "Model Access & Governance"
    poc: { initials: "EF", color: "green",  name: "" }
    activities: [ ... ]
channels:
  - aipm-tooling
  - aipm-general
  - aipm-announcements
---
```

All six tracks are already populated in the mockup — extract their content into front matter as part of conversion. Track-content body (the markdown area below `---`) is currently empty; reserve it for future free-form notes per track.

### Step 4 — Convert LOBs to a collection

`_lobs/card.md`:

```yaml
---
slug: card
name: "Card"
sub: "Consumer & Small Business cards"
status: live              # or "setup" — controls TBD chip + landing experience
color: blue               # avatar color
primary_poc:
  initials: "PN"
  name: ""                # TBD
secondary_poc:
  initials: "RB"
  name: ""                # TBD
channel: aipm-card
subteams:                 # only used when status == live
  - name: "Consumer Card PM"
    poc: { initials: "RB", color: "blue", name: "" }
    badge: { label: "Live", variant: "success" }
    activities:
      - "Weekly Consumer Card AIPM office hours"
      - "Shared prompt set for offers, servicing, and rewards workflows"
      - "Onboarding cohort: <strong>32 PMs</strong> completed Fluency I"
  - ...
resources:
  - { label: "Card Prompt Library",          url: "#", desc: "Versioned prompts for offers/fraud/servicing/rewards" }
  - { label: "Card Office Hours Calendar",   url: "#", desc: "Weekly Wednesday drop-ins" }
  - { label: "Card AIPM Intake Form",        url: "#", desc: "TBD", tbd: true }
  - ...
channels_full:
  - { name: "aipm-card",          desc: "primary Card channel"       }
  - { name: "aipm-card-consumer", desc: "Consumer Card PM"           }
  - { name: "aipm-card-smb",      desc: "Small Business Card PM"     }
  - { name: "aipm-general",       desc: "cross-LOB"                  }
  - { name: "aipm-wins",          desc: "all LOBs"                   }
---
```

Stub LOBs (`bank.md`, `wealth.md`, `commercial.md`, `auto.md`, `home-lending.md`) carry `status: setup` and just the basics (name, sub, primary_poc=TBD). The `_layouts/lob.html` template should branch on status — for `setup`, render a minimal "this LOB hub is being set up — POC is X" page with the share-cta but skip subteams/resources/recent-activity.

### Step 5 — Convert changelog to a collection

`_releases/2026-05-12-v1.6.0.md`:

```yaml
---
version: v1.6.0
date: 2026-05-12
tag: minor                    # major | minor | patch
headline: "PM AI Toolkit reaches all LOBs"
summary: |
  Rollout of the PM AI Toolkit is now complete across Card, Bank, Wealth,
  and Commercial. The same onboarding flow, same prompt library, same access
  tiers — everywhere a PM lives.
groups:
  Added:
    - "PM AI Toolkit available to PMs in Wealth and Commercial"
    - "Standardized onboarding flow across all LOBs (~12 min)"
    - "Card prompt library: 8 new prompts for rewards-PM workflows"
    - { text: "New section: By Line of Business", url: "/lobs/" }
  Changed:
    - "Office hours moved from Tuesdays to Wednesdays (attendance signal)"
    - "AIPM Fluency II rubric clarified around evals & measurement"
---
```

The changelog page (`changelog.html`) iterates `site.releases | sort: 'date' | reverse` and renders each through `_includes/release.html`.

The home page **does not show a "Recent updates" section** (intentionally removed — the program team wants the changelog to be less prominent). Don't reintroduce it. The only home-page nod to the changelog is a single footer link.

### Step 6 — Extract data: program, channels, lobs-table

```yaml
# _data/program.yml
- { id: recruiting,       label: "Recruiting",       desc: "Hiring pipeline, rubric updates, partnerships.",         poc_initials: "PN", poc_color: "blue"   }
- { id: communications,   label: "Communications",   desc: "All-hands updates, newsletter, external storytelling.",  poc_initials: "PN", poc_color: "violet" }
- { id: special-projects, label: "Special Projects", desc: "Time-boxed bets that don't fit cleanly into a track.",   poc_initials: "PN", poc_color: "green"  }
```

```yaml
# _data/channels.yml — the home-page Slack channels block
- { name: aipm-general,       desc: "main channel"            }
- { name: aipm-announcements, desc: "broadcast only"          }
- { name: aipm-wins,          desc: "share what's working"    }
- { name: aipm-blockers,      desc: "surface what isn't"      }
- { name: aipm-tooling,       desc: "tools & access"          }
- { name: aipm-fluency,       desc: "learning & office hours" }
- { name: aipm-card,          desc: "Card LOB"                }
- { name: aipm-bank,          desc: "Bank LOB"                }
```

The `_lobs` collection itself is the source of truth for the `/lobs/` index table — no separate data file needed; just iterate `site.lobs`.

### Step 7 — Includes (the small components)

Each of these is straight-line HTML extracted from the mockup; the conversion is mechanical.

- **`avatar.html`** — params: `initials`, `size` (sm/md/lg/xl), `color` (blue/violet/green/amber/rose/teal). Renders `<div class="avatar avatar--{size} avatar--{color}">{initials}</div>`.
- **`channel.html`** — params: `name`, `desc?`. Renders the pill.
- **`track-card.html`** — params: track object from `site.data.nav.tracks` + the matching `_tracks/<slug>.md`. Renders the home-page card.
- **`subtrack.html`** — params: a subtrack object.
- **`release.html`** — params: a release object.
- **`lead-block.html`** — params: lead object + track title.
- **`share-cta.html`** — params: `title`, `body`, optional `win_label`, `blocker_label`. Renders the wins/blockers banner.
- **`footer.html`** — only the home page footer surfaces the Changelog link; other pages just show Home. Drive via `page.show_changelog_in_footer` (default true on home).

### Step 8 — Wins / blockers link-outs

Put the destination URLs in `_config.yml`:

```yaml
links:
  wins:     "https://forms.example.com/aipm-wins"      # TBD
  blockers: "https://forms.example.com/aipm-blockers"  # TBD
```

`share-cta.html` reads `site.links.wins` and `site.links.blockers`.

### Step 9 — Logo

The sidebar has an inline SVG placeholder. Replace it with `<img src="/assets/img/logo.svg" alt="AI in Product Management">`. The CSS class `.brand-logo` already enforces a 4:1 aspect ratio and `max-height: 56px` — drop in any wide logo and it sizes correctly.

If the org's logo isn't 4:1, change one line in `styles.css`:

```css
.brand-logo { aspect-ratio: 4 / 1; }   /* adjust this ratio to match the real logo */
```

### Step 10 — Topbar search

The search box is **non-functional** in the mockup — purely a visual placeholder. The agent should either:
1. Remove it (cheapest), or
2. Wire it to Algolia DocSearch / `lunr.js` / the org's existing search backend.

Pick (1) unless the org has an internal search standard. If wiring up, the markup is in `_includes/topbar.html` and only needs an `<input>` swap.

---

## 5. Design system adaptation

The mockup uses Arial + a neutral-gray + blue accent palette. **All tokens are in one place: `:root` in `styles.css`.** Retheming is a token swap, not a CSS rewrite.

### 5.1 Tokens to remap

| Token                 | Mockup value     | What to change it to                          |
|-----------------------|------------------|-----------------------------------------------|
| `--font-sans`         | Arial stack      | House sans-serif stack                        |
| `--color-accent`      | `#2563eb` (blue) | House primary                                 |
| `--color-accent-bg`   | `#eff5ff`        | A 6–8% tint of the house primary              |
| `--color-bg-subtle`   | `#f7f8fa`        | House "card surface" gray                     |
| `--color-border`      | `#e3e6ec`        | House "1px hairline" gray                     |
| `--color-text`        | `#151921`        | House body text                               |
| `--color-text-muted`  | `#5a6473`        | House secondary text                          |
| `--radius-*`          | 4 / 6 / 10 / 14  | House radii                                   |
| `--space-*`           | 4–72px scale     | House spacing scale (the names are semantic — keep) |

### 5.2 Things NOT to change

- **Semantic class names** (`.subtrack`, `.lead-block`, `.release`, `.share`, `.b-track`, `.channel`, `.track-card`). These are the contract between this HTML and any future restyle.
- **Avatar color rotation.** The six avatar variants (`avatar--blue/violet/green/amber/rose/teal`) are used as a deterministic palette to distinguish people. Keep six options; remap to house palette if the originals clash. Color is meaningless beyond "consistent identity per person."
- **TBD chip.** `<span class="tbd">TBD</span>` is the placeholder marker. Either keep the styling or hide via a `--prod` build flag, but don't repurpose the class.

### 5.3 If the house system is SCSS

Split `styles.css` into:
- `_sass/_tokens.scss` — the `:root` block
- `_sass/_base.scss` — reset + base type
- `_sass/_layout.scss` — `.app`, `.sidebar`, `.topbar`, `.content`
- `_sass/_components.scss` — every component class

Import from `assets/css/styles.scss`. No rule changes required.

---

## 6. Placeholder content to replace

The mockup is intentionally placeholder-heavy. Search-and-replace targets:

| Pattern                                              | What it is                            | Source of truth     |
|------------------------------------------------------|---------------------------------------|---------------------|
| `<span class="tbd">TBD</span>`                       | Visible "fill this in" chip           | Inline; remove when filled |
| `Lead Name`                                          | Track lead name                       | `_tracks/<slug>.md` |
| `POC` (as a standalone label preceding the chip)     | Point-of-contact name                 | Same                |
| `JD`, `MR`, `AP`, `LK`, `SC`, `FP`                   | Track lead initials                   | Same                |
| `AB`, `CD`, `EF`, etc.                               | Subtrack POC initials                 | Same                |
| `WIDE LOGO` (inside the SVG)                         | Logo placeholder                      | `/assets/img/logo.svg` |
| All `href="#"`                                       | Slack URLs, wins/blockers forms       | `_config.yml: links` and `_data/channels.yml` |
| Stat-strip numbers (412 / 15 / 96 / 6) — *Direction B only, deleted, but if reintroduced* | Adoption numbers | Real telemetry, not hardcoded |
| Release dates and version numbers in `_releases/`    | Real changelog                        | Engineering input   |
| All initials on the LOB-table secondary POC column   | Real names                            | Org data            |

A `grep -rn 'tbd\|TBD\|Lead Name\|WIDE LOGO\|href="#"'` is the agent's job-completion checklist for content.

---

## 7. Behaviors & contracts

- **The sidebar must render byte-identically on every page.** Only `is-active` differs. If you find drift between sidebars, the include extraction failed — fix it before shipping.
- **Print stylesheet for the changelog.** Add a `@media print` block in `styles.css` that hides the sidebar/topbar and renders the release stream as a single-column document. The release-meta column should print inline (above each release headline), not as a sticky sidebar.
- **No client-side JS required.** The mockup has zero JS. Keep it that way unless search/analytics is added.
- **Accessibility.**
  - All link-only avatars are decorative — keep `role="img"` only where the avatar conveys identity (track lead block, subtrack POC). In dense tables, treat them as decorative.
  - The logo SVG already has `role="img"` + `aria-label`.
  - Wins/blockers buttons should open in a new tab (`target="_blank" rel="noopener"`) once wired to forms.
- **Mobile.** The mockup is desktop-first. At <900px the sidebar should collapse to a hamburger. Implementation is out of scope for the conversion task — flag it as a follow-up rather than hacking it in.

---

## 8. Acceptance criteria (definition of done)

The conversion is complete when:

1. All 9 mockup pages render under the SSG with **identical structure and class names**.
2. Adding a new LOB requires only adding one file under `_lobs/`.
3. Adding a new release requires only adding one file under `_releases/`.
4. Adding a new track requires (a) one file under `_tracks/` and (b) one entry in `_data/nav.yml`. The sidebar order is explicit, not glob-derived.
5. Sidebar markup lives in exactly one place (`_includes/sidebar.html`).
6. Design tokens live in exactly one place (`:root` in CSS, or `_tokens.scss`).
7. Wins/blockers and Slack URLs are configurable, not hardcoded.
8. The "Changelog" demotion holds: no top-nav link, no "Recent updates" section on home, no `v1.x` version stamp in headers or sidebar branding. Footer link on home only.
9. The "WIDE LOGO" placeholder is replaced with a real asset, OR the placeholder remains and is documented as a known TODO.
10. `bundle exec jekyll build` (or equivalent) succeeds with no warnings; site is deployable as static files.

---

## 9. Out of scope for this conversion

These are deliberate non-goals. Don't try to solve them as part of the SSG conversion — flag them for a follow-up:

- **Real wins/blockers intake form** (Google Form / Slack Workflow / ServiceNow integration).
- **Search.** Topbar search box is decorative.
- **Authentication / SSO.** The site is intentionally an open intranet page.
- **Mobile sidebar** (drawer / hamburger). Desktop-first for now.
- **Analytics.** Add separately if/when needed.
- **Real photos for track leads.** The avatar component is built for initials; photos can swap in later by replacing the avatar include's rendering — the structural commitment is "circle, 24–72px, identity-coded color."

---

## 10. Quick reference — file-by-file conversion table

| Mockup file                                | → Becomes                                                |
|--------------------------------------------|----------------------------------------------------------|
| `styles.css`                               | `assets/css/styles.scss` (or kept as-is)                 |
| `index.html`                               | `index.html` + `_layouts/home.html`                      |
| `tracks/<slug>.html` (×6)                  | `_tracks/<slug>.md` + `_layouts/track.html`              |
| `lobs/index.html`                          | `lobs.html` + `_layouts/default.html`                    |
| `lobs/card.html`                           | `_lobs/card.md` + `_layouts/lob.html`                    |
| (sidebar block, duplicated ×9)             | `_includes/sidebar.html` + `_data/nav.yml`               |
| (changelog release entries)                | `_releases/*.md` + `_layouts/changelog.html`             |
| (Slack channels block)                     | `_data/channels.yml` + `_includes/channel.html`          |
| (program-content cards)                    | `_data/program.yml`                                      |
| (LOB index table)                          | iterate `site.lobs` in `lobs.html`                       |

---

*End of spec.*
