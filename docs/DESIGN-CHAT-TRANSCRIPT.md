# AI in Product Management Microsite

_Started 2026-05-14 20:05 UTC_

---

## User

I need your help making a microsite for an internal project, ai in product management; the site should have a main page, and sub pages for the five "tracks" in the initiative: Tools and Infrastructure, AI Fluency, Context and Augments, Selection and Recruiting, Tracking and Measurement.

There are a number of slack channels for people to stay in touch with us, so we want a representative list.

Each track page will show the lead (including their picture), sub-tracks/teams, with a name, leader/POC, and list of activities.

There will also be a section for Program content, e.g. recruiting, communications, and special projects.

We want to collect "wins" and "blockers" from the community, so we need a prominent placement for those two links (don't worry about building the intake -- just dummy links)

AI in product is a company wide initiative, but we also want to connect users to resources that may exist in their own line of business, so there will be an LOB Activities section, with a table be line of business (e.g. Card, Bank, etc -- I can add more) with the primary poc, and bulleted links for LOB-specific resources.

Last, I want to publish a changelog -- when AIPM adds new content (not all changes), I want to list it like a release; we are evolving AIPM as though it is software.

I want you to build this mockup, then I will hand it to claude to turn into a jeckyl site (or equiv); claude will also need to adapt the design system to our local system, so use semantically easy to understand styles, etc. The look will be pretty Arial/modern intranet.

## Assistant

_[tool: list_files]_

_[tool: list_files]_

_[tool: questions_v2]_

The design system attached is empty, so I'll build with a clean intranet aesthetic (Arial/system fonts, semantic tokens that are easy to map to your house style later).

Let me ask a few questions so the mockup is useful and not full of placeholder slop.

## User

Questions answered:
- initiative_name: AI in Product Management
- visual_tone: Modern intranet (clean, sans-serif, lots of whitespace, calm)
- color_direction: Neutral grays + one accent (blue)
- leads: placeholders only
- subtracks: placeholders only
- lobs: placeholders only
- slack_channels: placeholders only
- wins_blockers_treatment: A single 'Share with us' banner with two buttons
- changelog_style: Decide for me
- program_content: placeholders only
- navigation: Left sidebar (docs-site style)
- page_count: AND the LOB top level page, and at least one Card page
- variations: 2 visual directions side-by-side on the home page

## Assistant

_[tool: update_todos]_

Got it. Plan locked. I'll build:
- A canonical site (Direction A — calm docs feel), with sidebar nav, all pages real and clickable
- An alternate home (Direction B — slightly more "dashboard" feel)
- `index.html` shows the two directions side-by-side via the design canvas

Let me set up scaffolding and todos.

_[tool: write_file]_

_[tool: write_file]_

Now the canonical home page (Direction A).

_[tool: show_html]_

_[tool: run_script]_

Let me batch-generate the five track pages with a script — they all share structure and differ only in content.

_[tool: run_script]_

_[tool: write_file]_

_[tool: write_file]_

_[tool: copy_starter_component]_

_[tool: copy_starter_component]_

_[tool: copy_starter_component]_

_[tool: write_file]_

The starter tool is failing — I'll pivot to a cleaner approach: side-by-side iframes for the compare view, which actually works better here (each home can scroll independently and stays a real, navigable page).

Now Direction B — the alternate home.

_[tool: write_file]_

Now the index.html — side-by-side comparison of both home directions.

_[tool: register_assets]_

_[tool: update_todos]_

_[tool: done]_

_[tool: fork_verifier_agent]_

Built and shipped. Here's what's on the page:

**`index.html`** — side-by-side compare of two home directions. Both share the same `styles.css` (semantic tokens, Arial, blue accent) so Jekyll handoff is identical either way.

- **Direction A** (`home.html`) — calm docs feel, narrow column, 2-col track grid
- **Direction B** (`home-b.html`) — wider dashboard feel, hero aside, stat strip, twin wins/blockers cards, tracks as feature rows

**Inner pages** (canonical, both directions link into them):
- `tracks/{tools-infrastructure, ai-fluency, context-augments, selection-recruiting, tracking-measurement}.html` — each with lead block, sub-tracks (with POC + activities list), related Slack channels, wins/blockers banner
- `lobs/index.html` — table of all 6 LOBs with primary/secondary POC, resources, channel
- `lobs/card.html` — detailed LOB hub template (sub-teams, resources, recent activity, Slack)
- `changelog.html` — semver-style release notes back to v1.0.0

**Notes for the Jekyll handoff:**
- Everything placeholder is marked inline with a `<span class="tbd">TBD</span>` chip so they're easy to find and replace
- The sidebar is duplicated in each page so it's easy to convert to a Jekyll `_includes/sidebar.html`
- All tokens live in `:root` of `styles.css` — retheming is a token swap, not a CSS rewrite
- Class names are semantic (`.subtrack`, `.lead-block`, `.release`, `.channel`, `.share`, `.b-track`) rather than utility soup

**Next steps you might want:**
- Real names + photos for the 5 leads (right now SVG avatar circles with initials)
- The other 5 LOB pages built from the Card template
- A real wins/blockers intake form (or wire the buttons to a Slack workflow/form URL)

## User

Apply comment

## Assistant

_[tool: run_script]_

Direction A it is. Consolidating: making it the canonical `index.html`, archiving Direction B in case you want to revisit, and updating all inner-page links.

_[tool: delete_file]_

_[tool: unregister_assets]_

_[tool: register_assets]_

_[tool: done]_

Direction A is now the canonical `index.html`. Cleanups:

- `home.html` removed; `index.html` is the home
- All inner pages (5 tracks, 2 LOB pages, changelog) updated to link to `index.html`
- `home-b.html` kept at root as an archived alternate (not linked from canonical pages) in case you want to revisit
- Compare view retired

## User

I prefer direction a

change log should be much less prominent
we can also dial back/remove the 'current release' content

please add a sixth track: future of the product

we also have a rectangular (approx 1:4 ratio, wide logo so please add a placeholder for that

## Assistant

_[tool: update_todos]_

_[tool: str_replace_edit]_

_[tool: run_script]_

_[tool: read_file]_

_[tool: run_script]_

_[tool: read_file]_

_[tool: grep]_

_[tool: read_file]_

_[tool: str_replace_edit]_

_[tool: str_replace_edit]_

_[tool: read_file]_

_[tool: run_script]_

Em-dash mismatch — file has the literal character, my string had `&mdash;`. Switching to script-based edit.

_[tool: grep]_

_[tool: delete_file]_

_[tool: unregister_assets]_

_[tool: run_script]_

_[tool: register_assets]_

_[tool: update_todos]_

_[tool: done]_

_[tool: fork_verifier_agent]_

Done. Changes applied:

**Logo** — sidebar brand is now a dashed-border wide rectangle (4:1) with "WIDE LOGO" inside, plus a small "AI in Product Management" caption below. Swap the inline `<svg>` for a real image when you have one.

**Changelog demoted** — removed from top sidebar nav, removed the "Recent updates" section from home, removed "v1.6" sub-line from sidebar brand, removed "Current release" from the home meta line, removed "we ship the program like software" / "we version the program" rhetoric from the changelog page itself, and removed the footer link from inner pages. Only the home page footer still surfaces "Changelog →".

**Track 06 — Future of the Product** added everywhere: sidebar (all pages), home grid (now a clean 3×2), and `tracks/future-of-product.html` with its own lead block (teal avatar), three sub-tracks (Research & Foresight, Vision Prototyping, Experimental Bets), and related Slack channels.

**Cleanup** — deleted the archived `home-b.html` since you committed to Direction A.

## User

Apply comment

## Assistant

_[tool: str_replace_edit]_

Removed. Header now leads with the H1.

## User

great; please write a detailed spec for an agent that needs to take this over and turn it into a static site generator compatible set of templates

## Assistant

_[tool: write_file]_

_[tool: show_to_user]_

Spec is at `SPEC.md` in your tab bar. It covers:

1. **What's in the project** — file tree + what each file is
2. **Information architecture** — binding route table + permalink contract
3. **Target SSG structure** — full Jekyll directory layout (Hugo/Eleventy equivalents are mechanical renames)
4. **10-step conversion plan** — sidebar extract → data files → collections → includes → wins/blockers config → logo → search → done
5. **Design system adaptation** — token-by-token remapping table + what NOT to change (semantic class names, avatar rotation)
6. **Placeholder content table** — every "TBD" pattern + where its source-of-truth should live
7. **Behaviors & contracts** — sidebar parity, print, a11y, mobile
8. **Acceptance criteria** — 10 checks for "done"
9. **Out of scope** — explicit non-goals (wins-form backend, search, auth, mobile drawer, real photos)
10. **File-by-file conversion table** — mockup → SSG target, mechanical mapping

A handoff agent should be able to work from this without further design conversations. The decisions you've already made — Direction A locked, changelog demoted, no version stamp, 6 tracks, wide logo placeholder — are all written down as binding rather than as suggestions.

