# Nadirion Company Website

Static marketing site for Nadirion, built around **Nadirion Desktop** (formerly the
Threat Operations Toolset) and its modules, and the company's **professional services**.
Every license starts with Nadirion Desktop ($150 per user per year), which includes the 4
Triage modules and the 8 Host Utilities; the other 21 modules are add-ons at $50, or $100
for Premium modules. Buyers purchase directly or through a certified reseller, and
companies and individuals can apply to become one.

Alongside the software, `services.html` describes six service lines: cybersecurity
consulting; threat intelligence (cyber, physical, and geopolitical); digital forensics;
ransomware negotiation; penetration testing (black-box, gray-box, white-box, and physical);
and deployment and custom tool development.
Services are quoted per engagement, with no published rates. New products and services
still in research or development are described on the "In Development" page until they
go on sale.

## Copy rules

The site describes what the software does and where it falls short, and nothing more:

- Describe the company in general terms. Do not name individuals or describe the staff
  (headcount, founders, backgrounds, or credentials), on the pages or in the structured
  data. Describe services by their scope and deliverables, not by who performs them.
- Other company facts (customers, reseller and government status, code signing, testing)
  appear only as stated by the owner. Anything not yet confirmed is a visible
  `[VERIFY: ...]` placeholder; search the repo for `[VERIFY` before publishing.
- Write in a formal, professional register: no contractions, and refer to the company as
  "Nadirion" rather than "we" or "us" where practical. Module documentation may address
  the reader as "you".
- Use typographic punctuation in page text: curly quotes and apostrophes (`&rsquo;`,
  `&ldquo;`, `&rdquo;`). Attribute values, scripts, and code samples keep straight
  quotes.
- Every module card ends with its main limitation (`Limit:`), and modules flag, score, or
  suggest rather than "detect" or "prove". AI Analysis scores are advisory; Malware Scan is
  a heuristic sweep, not antivirus.
- Words such as "verified", "encrypted", or "forensic" name a mechanism (a SHA-256 manifest,
  AES-256-GCM at rest) or are not used.
- `modules.html#free-tools` names the free tools that cover similar ground; keep it current
  when a module changes.

## Design

- **Palette:** black, white, and silver only, with metallic gradients for accent text
  (silver on dark sections, graphite on light ones; both come from `--metal`).
- **Theme:** astronomy and space, including an animated starfield, a constellation
  illustration in the About section, and zenith/nadir markers that tie back to the company
  name.
- **Typography:** Space Grotesk for display, Inter for body copy, JetBrains Mono for
  labels and the console mockups.
- **Motion:** scroll-driven and kept in `main.js` and the "Motion and finish" section at
  the end of `styles.css`, where each area (inner pages, heroes, type, scroll
  choreography, frame, surfaces, catalog and commerce) has its own block. A comet-style
  reading-progress line runs along the header.
  - **Heroes:** every hero has a starfield with depth and parallax, and its stars stretch
    into streaks when the page is scrolled fast. The home hero adds:
    - a headline that rises line by line, after which a glint lights its metal line
    - a sunrise drifting along the planet's rim
    - a product window that tilts toward the pointer, searches by itself, and catches one
      sweep of light, with a floating license panel over its corner

    Inner-page glyphs draw themselves stroke by stroke and turn away as the hero scrolls
    off.
  - **Section content:** headings rise word by word, ledes are uncovered line by line,
    and mono labels decrypt into place. Light sections open out from a rounded inset
    panel. Numbered sections carry a faint outlined numeral, and dark sections a soft
    horizon of light at their top edge.
  - **Page features:**
    - Stat figures count up, then catch a glint.
    - Consoles type themselves behind a glass finish.
    - The constellation draws in and turns.
    - The module ticker speeds up, reverses, and leans with the scroll.
    - On pricing, the license plans glide together.
    - On In Development, the stages fill in order.
    - On Resellers, the reseller requirements tick on and the verify band draws a seal.
    - The contact hero transmits under a radar sweep.
  - **Catalog:** a sliding category pill, filtering that animates cards into place, a
    floating filter bar, and an add button that twists into a check as the license tray
    springs up.
  - **Frame:** the header highlight glides between links. Wide screens get a section
    gauge in the margin. The mobile menu draws down like a blind, pages cross-fade where
    the browser supports view transitions, and the footer ends on a giant wordmark
    standing on a horizon.

  Cards lean toward the pointer, and primary buttons pull toward it. Everything that
  moves stops for visitors who prefer reduced motion, and the pages read fully without
  the script.

## Structure

```
index.html                  home: hero, how licensing works, module categories, services,
                            console, principles, resellers teaser, about
desktop.html                Nadirion Desktop: what every license includes, console, install
modules.html                module catalog: search, category filter, "add to license",
                            prices, limitations, free-tool comparison
services.html               professional services: six service lines, engagement stages,
                            engagement models, standards, software and services together
pricing.html                licensing model, price list, ways to buy,
                            buying steps, FAQ
resellers.html              reseller program: status, tracks, application form, verify
in-development.html         new products and services in research and development
contact.html                quotes (with the license being built), demos, engagements,
                            everything else
404.html                    not-found page (noindex, root-absolute links, not in the sitemap)
assets/css/styles.css       design tokens and all styling
assets/js/catalog.js        module ids, names, categories, tiers, bundles, and prices
                            (the commercial record)
assets/js/main.js           nav, menus, scroll effects, reveal, starfields, pointer
                            effects, catalog, license tray, forms
assets/img/                 logo mark, favicon, and the film-grain tile (SVG)
tools/sync-furniture.py     rewrites the shared header, footer, and breadcrumbs on every page
tools/sync-heads.py         rebuilds every page's <head> from one template
```

Every page lives at the repo root, so all internal links are flat filenames.

### Page furniture

The header and footer are duplicated in each file, since the site has no build step. Edit
`HEADER` or `FOOTER` in `tools/sync-furniture.py` and run it to update every page,
then run `tools/sync-heads.py` if a page's title or description changed. `404.html` is
served at any path, so both scripts write its links and assets as root-absolute URLs. The header links
Nadirion Desktop, Modules, Services, Pricing, Resellers, In Development, and a Request a
Quote button; the current page is marked with `aria-current="page"`. The footer is
deliberately short: one row with the logo and the same seven destinations, and one row
with the copyright and contact email.

### Structured data

`tools/sync-heads.py` writes each page's JSON-LD from what the page already shows, so the
two cannot drift: the organization on every page, the website on the home page, the
software application on `desktop.html`, a breadcrumb trail from the page's `.crumb`
links, a `FAQPage` from any `<div class="faq">` (each `<summary>` and the paragraph after
it), and on `services.html` one `Service` per `<article class="focus-card" id="...">`,
using its `<h3>` and first paragraph. Re-run it after editing a question, an answer, or a
service card.

## Selling: modules, prices, and quotes

### Module catalog

`modules.html` lists every module as an `<article class="mod-card">` grouped by category.
The module set mirrors `launcher/modules.py` in the Threat-Operations-Toolset repo: the 33
modules in shipping sections are sold as add-ons, and the two in its Development Preview
section (Intelligence Map, Investigation Queue) are shown as "in development" without an
add button. Each card's `data-aliases` holds the launcher's search aliases (plus a few
extra terms for the site's search), so the site finds the same modules the app does
("autoruns", "evtx", "netstat"). Keep any term the app does not support out of the home
hero's demo searches in `main.js`.

When a module is added, removed, or renamed, update three places together: its card in
`modules.html`, its entry in `assets/js/catalog.js` (same id), and the counts quoted on the
home, desktop, and pricing pages. The ticker of module names on the home page is built from
`catalog.js`, so it follows on its own.

### Prices

Prices live in `assets/js/catalog.js`, as annual subscriptions per user in US dollars:

- `desktop.price`: Nadirion Desktop, the base license every add-on runs in.
- `tiers`: `included` (comes with the Desktop, price 0), `standard` (add-on), and
  `premium`. Each module names its `tier`. Included modules show a static "Included with
  Nadirion Desktop" label on their card instead of an add button, and never enter a
  license selection.
- `preview.note`: the Preview discount ("30% off for our first 25 customers"), shown on
  the price list and the quote form. Mark a module with `preview: true` to add a "Preview"
  tag to its card. Its running total stays at the tier price, because the discount applies
  only to some customers and is applied on the quote. No module is in Preview today.

The module cards, the price list on `pricing.html` (elements with `data-list-price`), the
license tray, and the quote form all read these numbers. The tray and quote form keep a
running total (Desktop plus each add-on), and the quote form multiplies it by the number of
users entered. A price left as `null` renders as `pendingLabel`, a visible
`[VERIFY: $__]`. Prices are also written into the page copy (hero ledes, the pricing
page's plan cards and example, the FAQ), so search for the old figure when a price changes.

### The license being built

The "Add to license" buttons store the selected module ids in `localStorage`
(`nadirion.license.modules`), with an in-memory fallback when storage is unavailable. The
tray's Request a Quote link also carries the ids in the URL (`?modules=a,b`), and the
contact page lists them in the quote box and sends them with the request.

### Forms

The contact and reseller forms (`form.js-send`) send in one of two ways:

- **With `data-endpoint` set** on the `<form>` to any form-handling URL that accepts a POST
  and answers 2xx, the form posts there and confirms only after a successful response.
- **Without it** (the default), submitting opens the visitor's email app with a message to
  `contact@nadirion.us` (override with `data-to`) already written, and says so. Nothing is
  reported as sent when it was not.

Rows marked `data-show-when="field:value|value"` appear only while that field has one of
those values; while hidden they are disabled, so their required fields do not block
sending. The contact form uses this for the reseller fields and for the Timeframe field,
which appears only for the service topics.

Links preselect the contact form's topic with `contact.html?interest=<value>`, where the
value is an `<option>` in `contact.html`. The service lines use `services` (general),
`consulting`, `intelligence`, `forensics`, `negotiation`, `pentest`, and `development`; add an
option there whenever a page links to a new value.
