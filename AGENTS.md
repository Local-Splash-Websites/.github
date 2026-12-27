# VibeSite agent guide

Every website repository in the **Local-Splash-Websites** organization is a *VibeSite*: a static site that Local
Splash's Deploy service builds and hosts. This is the one guide for all of them. Each site repository's own `AGENTS.md`
is a short pointer here, plus notes about that particular site. Read both before changing anything.

Change this guide here, by pull request: every site reads it live. `docs/` and `schemas/` mirror the shared runtime's
specs and Deploy's build copies, so change a spec in all three places together.

Specs (in this repository):

| Spec | Contract (JSON Schema) | Guide |
|---|---|---|
| `data/site.json` | [`schemas/site.schema.json`](https://github.com/Local-Splash-Websites/.github/blob/main/schemas/site.schema.json) | [`docs/site-json.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/site-json.md) |
| `config/cta.json` | [`schemas/cta.schema.json`](https://github.com/Local-Splash-Websites/.github/blob/main/schemas/cta.schema.json) | [`docs/cta.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/cta.md) |
| `config/faq.json` | [`schemas/faq.schema.json`](https://github.com/Local-Splash-Websites/.github/blob/main/schemas/faq.schema.json) | [`docs/faq.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/faq.md) |
| Click-expand (photo galleries) | Markup: `data-vs-gallery` + `<figure>`/`<figcaption>` | [`docs/gallery.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/gallery.md) |

Each site repository also carries copies of the schemas in `build/`, and every deployed site serves the guides at
`/vibesite-runtime/v1/docs/site-json.md`, `/vibesite-runtime/v1/docs/cta.md`, `/vibesite-runtime/v1/docs/faq.md` and `/vibesite-runtime/v1/docs/gallery.md`.

## Layout

| Path | What it is | Who changes it |
|---|---|---|
| `src/` | The pages: HTML files that are [Jinja](https://jinja.palletsprojects.com/) templates, plus `src/assets/` (CSS, JS, images, fonts) | You |
| `data/site.json` | Business facts: name, phone, address, hours, links, brand colours | **Deploy only** (Site registry) |
| `config/cta.json` | Calls to action: popups, bars, tabs | You, by pull request |
| `config/faq.json` | Frequently asked questions | You, by pull request |
| `build/render.py`, `build/*.schema.json`, `build/requirements.txt` | The renderer and the contracts it validates | Deploy (Groomer) |
| `Dockerfile`, `apache/site.conf` | Stage 1 renders `src/` into `public/`; stage 2 serves it with Apache and the shared proxies | Deploy (Groomer) |
| `.vibesite/state.json` | Which Groomer migrations this repository has had | Deploy (Groomer) |

Files Deploy owns are replaced by the Groomer. Change them by changing Deploy, not this repository.

## Deploy contract (keep these or the site won't deploy)
- **`/Dockerfile` at the repository root.** Deploy builds it with Coolify's Dockerfile build pack from the `main` branch. A merge to `main` is a production deploy.
- The image serves HTTP on **port 80**, `GET /` returns 200, and the image includes `curl` (Coolify's healthcheck runs it inside the container).
- **No secrets in the repository.** Runtime settings are environment variables set in Deploy; document each one in `.env.example`.
- Every page's URL is its file name without `.html`: `src/about.html` is `/about`, `src/services/towing.html` is `/services/towing`.

## Shared modules (use these; don't copy or reimplement them)
| Need | Use | Notes |
|---|---|---|
| Lead forms | `<form data-ls-form method="post" action="/v1/lead">` plus `<script src="/assets/js/ls-form.js" defer>` | Proxied to the shared lead service, which identifies the site by its domain. Name fields `name`, `phone`, `email`, `message`. Keep a hidden honeypot input named `website` (off-screen, `tabindex="-1"`, `autocomplete="off"`); the service also rate-limits. Don't add a captcha. |
| Browser runtime | `<link rel="stylesheet" href="/vibesite-runtime/v1/vibesite-runtime.css">` and `<script src="/vibesite-runtime/v1/vibesite-runtime.js" defer>` in every page's `<head>` | Menu drawer, carousels, maps, click tracking and the CTA plugin. Same-origin through the `/vibesite-runtime/` proxy. `v1` stays backward compatible. |
| Click-expand: images open full screen | `data-vs-gallery` on the gallery's container; each image a `<figure>` with an `<img>` and a `<figcaption>` | The runtime opens the image full screen with the figcaption as its description (arrows, swipe, keyboard). No lightbox code or library of your own. See below. |
| Business facts | `data/site.json` through placeholders | See below. |
| Calls to action | `config/cta.json` | See below. |
| Frequently asked questions | `config/faq.json` | See below. |

## Business facts: `data/site.json`

Contract: `build/site.schema.json`. Full guide: [`docs/site-json.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/site-json.md).

- Deploy fills it from the client's RelevantYellow profile and commits it. **Don't edit it in git**: Deploy reports the
  edit as drift and won't update the file until someone resolves it. To show a different value, ask for it to be
  changed in Deploy (Site registry → this site).
- Top-level keys: `schemaVersion`, `site` (`username`, `profileId`; Deploy's), `business`, `brand`, `custom`.
  `schemaVersion` 2 (any site with a RelevantYellow profile) is the profile's export stored as it comes, so it also has
  `profile`, `contact`, `hours`, `serviceAreas`, `serviceAreaText`, `media`, `featuredServices` and `collections`.
  Version 1 has only the five keys above. Pages use `business.*` and `custom.*` in both.
- `business` uses schema.org names: `name`, `telephone` (E.164, `+13192498014`), `email`, `url`,
  `address` {`streetAddress`, `addressLocality`, `addressRegion`, `postalCode`, `addressCountry`}, `geo`
  {`latitude`, `longitude`}, `openingHoursSpecification` [{`dayOfWeek`: ["Monday", …], `opens`: "08:00",
  `closes`: "17:00"}], `logo`, `sameAs` [profile URLs]. A field without a value is left out.
- `brand`: `accent`, `accent_text` (#rrggbb), `radius` (px), `font`, `heading_font`. CTAs use it to match the site.
- `custom`: anything else, in lowerCamelCase (`reviewUrl`, `googlePlaceId`, `serviceRadiusMiles`).

**Never type a business fact into a page.** Use the placeholders, so a change in Deploy reaches every page:

| Write | Renders |
|---|---|
| `{{ business.name }}` | the business name |
| `<a href="{{ business.telephone \| tel_uri }}">{{ business.telephone \| phone_national }}</a>` | a call link showing (832) 554-4233 (also `phone_dashed`, `phone_dotted`, `phone_international`) |
| `{{ business.address \| address_line }}` | 10063 Timberoak Drive, Houston, TX 77080 |
| `{{ business.openingHoursSpecification \| hours_range("Monday", "8:00 am - 5:00 pm") }}` | Monday's hours, in the sample's style |
| `{{ business.email \| mailto }}`, `{{ business.sameAs \| same_as("facebook") }}` | mailto: link, first matching profile URL |
| `<script type="application/ld+json">{{ business \| jsonld }}</script>` | schema.org JSON-LD (put it in every page's `<head>`) |

Guard optional values with `{% if business.email %}…{% endif %}`. Wrap any text that must contain `{{` or `{%`
(inline scripts, for example) in `{% raw %}…{% endraw %}`.

## Calls to action: `config/cta.json`

Contract: `build/cta.schema.json` (every field has a description). Full guide with examples: [`docs/cta.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/cta.md).

- Popups, bars and tabs live in this file **and nowhere else**. Don't add popup markup or scripts to pages; the build
  embeds the file and the runtime renders it on every page.
- The file: `{"$schema": "../build/cta.schema.json", "version": 1, "timezone": "America/Chicago", "ctas": [ … ]}`.
  An empty `ctas` list shows nothing.
- Each CTA needs `id` (lower-case letters, digits, dashes), `format`, `headline` (≤ 80 characters) and `goal`.

| `format` | Use it for |
|---|---|
| `bottom_bar` | Calls on phones; the default for urgent services. Doesn't block anything. |
| `top_bar` | Announcements: holiday hours, a seasonal offer |
| `popup` | One clear offer on desktop. `"position": "bottom_right"` makes it a non-blocking corner card. |
| `fullscreen` | Rarely: one very strong desktop offer |
| `edge_tab` | A permanent, quiet entry point ("Free quote") |

| `goal` | The button |
|---|---|
| `call` | calls `business.telephone` (or `button.tel`, E.164) |
| `lead_capture` | opens a short form (`lead_form.fields`, default `["name", "phone"]`) that posts to `/v1/lead` |
| `link` | goes to `button.url` (`"action": "scroll"` with `"url": "#id"` scrolls instead) |

Optional fields: `eyebrow` (≤ 40), `text` (≤ 240), `button` {`label`, `action`, `url`, `tel`}, `devices`
(`["mobile"]`, `["desktop"]`), `mobile_format`, `trigger` {`delay_s`, `scroll_pct`, `exit_intent`, `click`},
`pages` {`include`, `exclude`} (paths without `.html`; `"*"`, `"/"`, `"/services/*"`), `schedule` {`start`, `end`}
(`YYYY-MM-DD`), `hours` (`"open"` / `"closed"`), `frequency` {`dismiss_days`}, `suppress_when`, `suppress_days`,
`dismiss_label`, `minimize_to: "edge_tab"`, `minimized_label`, `image` {`src`, `alt`}, `enabled`, `theme`.

Rules the runtime already enforces: phones get a `bottom_bar` instead of a modal; one modal at a time; a closed CTA
stays hidden 7 days; visitors who sent a lead don't see CTAs for 30 days. Your rules: one modal per page at most, don't
combine a `bottom_bar` and a `popup` on the same device (use `devices` to split them), exclude `/contact` from lead
popups, leave `theme` out unless asked. Preview any CTA without waiting for its trigger with `?vs_cta=<id>`.

```json
{
  "$schema": "../build/cta.schema.json",
  "version": 1,
  "ctas": [
    { "id": "call-bar", "format": "bottom_bar", "devices": ["mobile"], "eyebrow": "Open 24/7",
      "headline": "Need help right now?", "goal": "call" },
    { "id": "free-quote", "format": "popup", "devices": ["desktop"], "headline": "Get your free quote today",
      "text": "Tell us what you need and we'll call you back.", "goal": "lead_capture",
      "trigger": { "delay_s": 10, "exit_intent": true }, "pages": { "exclude": ["/contact"] },
      "dismiss_label": "No thanks", "minimize_to": "edge_tab", "minimized_label": "Free quote" }
  ]
}
```

## Frequently asked questions: `config/faq.json`

Contract: `build/faq.schema.json` (every field has a description). Full guide: [`docs/faq.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/faq.md).

- The site's FAQ items live in this file **and nowhere else**. Don't edit the questions inside the page markup; the
  shared runtime puts each page's items into its FAQ section (a `<div data-vs-faq></div>` placeholder, or the migrated
  Duda accordion, which it replaces in place and keeps the heading above it).
- The file: `{"$schema": "../build/faq.schema.json", "version": 1, "faqs": [ … ]}`.
- Each item needs `title` (the question, plain text) and `description` (the answer: plain text, or HTML for formatting
  and links: `p`, `br`, `strong`, `em`, lists, `a href`).
- Optional: `pages` (a list of paths, or `{"include": [...], "exclude": [...]}`; left out means every page with an FAQ
  section), `enabled` (`false` hides it), `rank` (lowest first; ties keep file order; use 10, 20, 30), `id` (anchor
  `#faq-<id>`), `group` (only when a page has more than one FAQ section).
- Migrated sites get this file from Dudaport, which extracts the questions from the Duda accordions.
- Write each question as a customer asks it, answer it in the first sentence, and don't repeat near-identical questions
  on one page. The runtime adds `FAQPage` structured data; Google shows FAQ rich results only for government and health
  sites, so this is structure, not a rich-result tactic.

```json
{
  "$schema": "../build/faq.schema.json",
  "version": 1,
  "faqs": [
    { "id": "cost", "title": "How much does junk removal cost?", "description": "Most jobs fall between $100 and $600.", "rank": 10 },
    { "id": "quote", "title": "How do I get a quote?",
      "description": "<p>Use our <a href=\"/contact\">contact form</a>.</p>", "pages": { "exclude": ["/contact"] }, "rank": 20 }
  ]
}
```

## Click-expand (photo galleries)

**"Click-expand"** is the name for this feature. When a request asks for click-expand (or click to expand, lightbox,
zoom, "open the photos bigger") on a page's images, implement it with `data-vs-gallery` as below, and nothing else.
Full guide: [`docs/gallery.md`](https://github.com/Local-Splash-Websites/.github/blob/main/docs/gallery.md).

```html
<ul class="gallery" data-vs-gallery>
  <li><figure>
    <img src="/assets/images/panel-800.webp" srcset="/assets/images/panel-800.webp 800w, /assets/images/panel-1600.webp 1600w"
         sizes="(max-width: 700px) 100vw, 320px" alt="New 200 amp panel on a garage wall" loading="lazy">
    <figcaption>New 200 amp panel with labelled breakers, La Quinta.</figcaption>
  </figure></li>
</ul>
```

- The page must load the runtime (Shared modules above); nothing else is needed. Never add a lightbox script or library.
- The viewer shows the widest `srcset` image (or `data-full` on the figure, or an `<a href>` to an image file around the
  `<img>`), and the figcaption's text under it. Mark a heading with `<span data-caption-title>` and the rest with
  `<span data-caption-text>`; `data-caption="…"` on the figure shows different text in the viewer.
- A figure that should link to a page instead: `data-vs-gallery-skip`. Links inside a figcaption still navigate.
- Check: click an image; the large image and its description appear, arrows and Escape work.
  `document.querySelectorAll('.vs-lightbox-trigger').length` in the console equals the number of images.
- Duda ports keep their `.dmPhotoGallery` markup, which the runtime also expands: leave it unless you rebuild the gallery.

## Other files in `config/`

`config/cta.json` and `config/faq.json` are the files in `config/` today. New site settings that a site's own developers change by pull
request will go in `config/` too, each with a schema in `build/` and a section in this guide. Don't invent new files
there; ask for them to be added to the standard.

## Site-specific notes

Notes about one site (quirks of its markup, the client's wishes, why a page is built a certain way) go in that
repository's `AGENTS.md`, below the `vibesite:standard end` marker. Deploy's Groomer rewrites only the part between the
markers, so notes there are kept. A site migrated from Duda has a note saying so: its `src/` still carries Duda's
markup and CSS, so scope new CSS tightly (Duda's `#dm ...` rules are very specific), and `report/` lists what the
migration found (it isn't deployed).

## Conventions
- Phone numbers are `tel:` links built from `business.telephone` (the runtime tracks clicks on them).
- Tracking (GTM / Google Ads) comes from site settings and the runtime, never from snippets pasted into pages.
- Files under `/assets/` are cached for a year: give a changed file a new name, or link it with `?v=<hash>`.
- Work on a branch and open a pull request. Don't push straight to `main`.

## Verify before opening a pull request
- `pip install -r build/requirements.txt && python build/render.py` renders `src/` into `public/` and fails on an
  invalid `data/site.json`, `config/cta.json` or `config/faq.json`. It warns about placeholders `data/site.json` doesn't have.
- `docker build .` succeeds, and every page returns 200 from the container.
