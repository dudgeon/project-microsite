# Template-Region Marker Inventory

Every HTML file in this demo is annotated with HTML-comment markers that
identify (a) regions that should become **shared partials/includes** when
porting to an SSG, and (b) the **page-unique body** of each page.

These comments are non-rendering. Grep is your friend:

```sh
grep -rn 'TEMPLATE-REGION START' .
grep -rn 'PAGE-CONTENT START'    .
grep -rn 'FILE:'                 .
```

## Marker types

### `<!-- TEMPLATE-REGION START: <name> --> … <!-- TEMPLATE-REGION END: <name> -->`

Wraps a block that should be extracted into a shared partial. Four names
are used across the site:

| Name        | Appears in                  | Becomes (Jekyll example)        |
|-------------|-----------------------------|---------------------------------|
| `sidebar`   | every page (10 occurrences) | `_includes/sidebar.html`        |
| `topbar`    | every page (10 occurrences) | `_includes/topbar.html`         |
| `share-cta` | home + 6 tracks + 2 lobs    | `_includes/share-cta.html`      |
| `footer`    | every page (10 occurrences) | `_includes/footer.html`         |

The opening comment for each region includes a short description of the
contract — what varies per page, what the recommended parameter shape is,
and a pointer to the relevant section of `HANDOFF.md`.

### `<!-- PAGE-CONTENT START: <name> --> … <!-- PAGE-CONTENT END: <name> -->`

Wraps the **unique body** of each page — i.e., the part that lives in the
page's own layout or in the page's front-matter body. Names are derived
from the page's `NAV KEY`:

| Name                              | File                                         |
|-----------------------------------|----------------------------------------------|
| `home`                            | `index.html`                                 |
| `changelog`                       | `changelog.html`                             |
| `track--tools-infrastructure`     | `tracks/tools-infrastructure.html`           |
| `track--ai-fluency`               | `tracks/ai-fluency.html`                     |
| `track--context-augments`         | `tracks/context-augments.html`               |
| `track--selection-recruiting`     | `tracks/selection-recruiting.html`           |
| `track--tracking-measurement`     | `tracks/tracking-measurement.html`           |
| `track--future-of-product`        | `tracks/future-of-product.html`              |
| `lob-index`                       | `lobs/index.html`                            |
| `lob--card`                       | `lobs/card.html`                             |

The footer region is NOT inside PAGE-CONTENT — it's a separate shared
partial that sits below the page-unique body.

### `<!-- FILE: … -->` (top-of-file header)

Every page starts with a multi-line header comment between `<!doctype html>`
and `<html lang="en">` capturing:

* `FILE:`       — the file path
* `PAGE ROLE:`  — what this page is
* `NAV KEY:`    — the key that drives sidebar `is-active`
* `LAYOUT:`     — the SSG layout this page should use
* `PERMALINK:`  — the output URL
* PAGE ANATOMY  — top-to-bottom breakdown of the page's sections
* DATA SOURCES  — the YAML/collection inputs the page needs
* INTENTIONAL OMISSIONS / BINDING RULES — anything special

For the home page the header is the most detailed. The six track pages
share a layout, so only `tools-infrastructure.html` carries the canonical
anatomy and the other five point at it.

## Quick stats

```sh
$ grep -c 'TEMPLATE-REGION START' index.html         # → 4
$ grep -c 'TEMPLATE-REGION START' tracks/*.html      # → 4 per file × 6 = 24
$ grep -c 'TEMPLATE-REGION START' lobs/*.html        # → 4 per file × 2 = 8
$ grep -c 'TEMPLATE-REGION START' changelog.html     # → 3 (no share-cta)
```

The changelog has no `share-cta` region — wins/blockers are not surfaced
on the changelog page itself (the changelog is intentionally a low-noise
read-only stream).

## Region nesting diagram

Every page follows this nesting (with `share-cta` optional):

```
<body>
  <div class="app">
    [TEMPLATE-REGION: sidebar]   <aside class="sidebar"> … </aside>
    <main class="main">
      [TEMPLATE-REGION: topbar]  <div class="topbar"> … </div>
      <div class="content"|"content content--wide">
        [PAGE-CONTENT: <name>]
          <header class="page-header"> … </header>
          [TEMPLATE-REGION: share-cta]   <section class="share"> … </section>
          <section class="section"> … </section>
          …more sections…
        [/PAGE-CONTENT]
        [TEMPLATE-REGION: footer]  <footer class="footer"> … </footer>
      </div>
    </main>
  </div>
</body>
```

Note: on **track** pages the share-cta sits at the BOTTOM of the page
(just before the footer) instead of the top. The HTML region marker
locates it correctly regardless.
