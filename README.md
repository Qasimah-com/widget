# @qasimha/widget

New to Qasimha? Start with [Getting started](../docs/getting-started.md) for the overall
integration flow; this page covers the on-site messaging widget only.

Qasimha on-site messaging for merchant web pages: an instalment summary badge for product, cart
and checkout pages ("split into 4 monthly payments of [symbol] 300"), a benefits tile for the cart,
a static "pay in instalments with Qasimha" card for the payment-method list, and an FAQ accordion.
Everything carries the Qasimha identity: the official logotype (the coral «قسّمها» pill), the brand
colours and, when the font files are hosted beside the bundle, the Outreque / Zanjabeel typefaces.
One script, zero runtime dependencies, Shadow DOM isolation, no cookies, no storage, no tracking.

Using Angular or React? `@qasimha/angular-sdk` and `@qasimha/react-sdk` load this script for you (their
`widget: { scriptUrl, integrity }` option); you still host the file as described below.

## Minimum setup

Every page uses the same five labels: **Required**, **Conditional**, **Recommended**, **Optional**
and **Do not send**. They are explained in
[Integration requirements](../docs/integration-requirements.md).

| # | What | Required |
|---|---|---|
| 1 | A publishable key (`pk_test_…` or `pk_live_…`) in `window.qasimhaWidgetConfig.publicKey`, set before the script loads. | **Required** |
| 2 | The widget script, served from your site and loaded on the page. | **Required** |
| 3 | A `<qasimha-widget>` element. For a plan badge, its `amount` attribute. | **Required** |
| 4 | `integrity` and `crossorigin` on the script tag. | **Recommended** |
| 5 | The key supplied by your backend instead of typed into the page. | **Recommended** |
| 6 | `script-src` and `connect-src` entries in your Content Security Policy. | **Conditional**: required when your site sends a CSP |

```html
<script>window.qasimhaWidgetConfig = { publicKey: 'pk_test_XXXXXXXX' };</script>
<script defer src="/qasimha/qasimha-widget.js"></script>

<qasimha-widget amount="1200"></qasimha-widget>
```

**Your server:** nothing is required for the widget. It uses only the publishable key, never the
secret key, and it does not take payment: checkout is a separate, server-side integration.

Everything else in this README is **Optional**: language, layouts, the card snippet and FAQ types,
custom templates, styling, brand fonts and the JavaScript API.

## Install and host

Version 0.1.0 is **not yet published** to npm or to a Qasimha CDN. You build the script from a copy
of this repository and serve it from your own site. You need Node.js 20.19 or later (tested with
Node.js 22 and npm 10).

```bash
# In your copy of this repository
cd widget
npm ci
npm run build     # writes dist/qasimha-widget.js and dist/qasimha-widget.js.sri
cat dist/qasimha-widget.js.sri    # the integrity value, sha384-…
```

Copy `dist/qasimha-widget.js` into your site's static files (for example `public/qasimha/`) and
load it with the integrity value from the `.sri` file:

```html
<script>
  window.qasimhaWidgetConfig = {
    publicKey: 'pk_test_XXXXXXXX',   // Required: pk_test_… (sandbox) or pk_live_… (production)
    lang: 'ar',                      // Optional: 'ar' (default) or 'en'
  };
</script>
<script defer
        src="/qasimha/qasimha-widget.js"
        integrity="sha384-…"
        crossorigin="anonymous"></script>

<qasimha-widget type="summary" amount="1200" inline-type="2"></qasimha-widget>
<qasimha-widget type="card-snippet"></qasimha-widget>
<qasimha-widget type="faq"></qasimha-widget>
```

Rebuild and update the `integrity` value whenever you take a new version of the widget.

**As an npm package from a file.** If your front end has a build step, you can install the widget
as a package and copy the script into your static files as part of that build:

```bash
# In your copy of this repository
cd widget
npm ci
npm pack          # writes qasimha-widget-0.1.0.tgz (contains dist/qasimha-widget.js and .sri)

# In your project
mkdir -p vendor
cp <path-to-repository>/widget/qasimha-widget-0.1.0.tgz vendor/
npm install ./vendor/qasimha-widget-0.1.0.tgz
cp node_modules/@qasimha/widget/dist/qasimha-widget.js public/qasimha/
```

The package has no JavaScript entry point to `import`; it only carries the script and its hash.

Once published: `npm install @qasimha/widget` (then the same copy step). A hosted Qasimha URL for
the script may be offered later; until then, self-hosting is the only supported route.

After a price change on a single-page store, either set the `amount` attribute (the element
re-renders on its own) or call `window.QasimhaWidget.refresh()` to re-read the config and
re-render every element on the page.

## Configuration

The full guide for every platform is [docs/configuration.md](../docs/configuration.md). The widget
needs only the publishable key; it does not use return URLs.

### Sandbox and production

The environment follows the publishable key. There is no separate switch to set.

| Environment | Publishable key | API host the widget calls |
|---|---|---|
| Sandbox (testing) | `pk_test_…` | `https://api-uat.qasimha.com` |
| Production | `pk_live_…` | `https://api.qasimha.com` |

Only the publishable key goes in the page. Never put a secret key (`sk_…`) in
`window.qasimhaWidgetConfig`; the widget refuses anything that is not `pk_test_…` / `pk_live_…`.

### Recommended: key from your backend

Let your backend supply the key from its own environment variable (`QASIMHA_PUBLISHABLE_KEY`), so
sandbox and production are switched on the server without changing the page. Either render it into
the page template:

```html
<script>
  window.qasimhaWidgetConfig = { publicKey: '{{ QASIMHA_PUBLISHABLE_KEY }}', lang: 'ar' };
</script>
```

or fetch it from an endpoint on your backend, then re-render:

```js
const config = await fetch('/api/qasimha/config').then((r) => r.json());
window.qasimhaWidgetConfig = { publicKey: config.publicKey, lang: config.language ?? 'ar' };
await window.QasimhaWidget.refresh();
```

A static key in the HTML also works; you then edit the page to move from `pk_test_…` to
`pk_live_…`.

### Options (`window.qasimhaWidgetConfig`)

| Key | Type | Required | Default | Notes |
|---|---|---|---|---|
| `publicKey` | string | **Required** | — | Must match `^pk_(test\|live)_[A-Za-z0-9]+$`, otherwise nothing renders and one `console.warn` is logged. |
| `lang` | `'ar'` \| `'en'` | **Optional** (default `'ar'`) | `'ar'` | Unknown values fall back to `'ar'`. |
| `country` | `'SA'` | **Optional** (default `'SA'`) | `'SA'` | Anything else renders nothing. |
| `css` | string | **Optional** | `''` | Extra CSS injected inside the shadow root (targets the `.qw-*` classes below). |
| `style.fontSize` | CSS length | **Optional** | inherit | e.g. `'14px'`. |
| `style.badgeRatio` | number 0.5–3 | **Optional** (default `1`) | `1` | Scales the badge text. |
| `style.borderRadius` | CSS length | **Optional** (default `'14px'`) | `'14px'` | Badge and card corner radius. |
| `style.primaryColor` | CSS colour | **Optional** (default `'#fd6c43'`) | `'#fd6c43'` | Qasimha coral: selected plan, focus rings, icons. Links use a darker coral (`--qw-link`) for contrast. |
| `fonts` | `false` | **Optional** | — | `false` keeps the store's own font instead of the brand fonts. |
| `fontsUrl` | URL | **Conditional**: required when the brand fonts are not in `fonts/` beside the bundle and you want them | beside the bundle | Folder holding the brand `.woff2` files (see Brand fonts). |
| `logoUrl` | https URL | **Optional** | — | Image shown in place of the built-in wordmark. |
| `apiBaseUrl` | string | **Optional**. Leave it out in sandbox and production | by key prefix | Overrides the API host. For testing against a local mock only. Must be `https`; `http` is accepted for `localhost` / `127.0.0.1` only. |

Every value is validated; a malformed value is ignored (style tokens) or blocks rendering
(`publicKey`, `country`, `apiBaseUrl`).

### Switching to production

Unmarked steps are **Required**.

1. Get your live publishable key (`pk_live_…`) from the production Merchant Portal (Settings → API Keys).
2. Set `QASIMHA_PUBLISHABLE_KEY=pk_live_…` on your production server (or edit the static key).
3. Remove any `apiBaseUrl` override.
4. (Conditional: only if your site sends a Content Security Policy) Allow `https://api.qasimha.com`
   in `connect-src` (see below).
5. Open a product page and check that the badge shows plans.

## Elements

### `<qasimha-widget type="summary">`

| Attribute | Required | Notes |
|---|---|---|
| `amount` | **Required** | Strict decimal `^\d{1,9}(\.\d{1,2})?$`, e.g. `1200` or `300.50`. Anything else renders nothing. |
| `type` | **Optional** (default `summary`) | `summary` is used when the attribute is left out. |
| `inline-type` | **Optional** (default `2`) | `0`–`6`. See below. |
| `lang` | **Optional** (default: config `lang`) | Per-element override of the config language. |

| `inline-type` | Layout |
|---|---|
| `0` | Custom template: the widget fills your own markup (see below). |
| `1` | Compact one-liner: wordmark pill · `4 × [symbol] 300` · Learn more. |
| `2` | Default badge: bordered box, wordmark pill, summary sentence, trust line, Learn more. |
| `3` | Wordmark block at the inline-start side, no border. |
| `4` | Text-only sentence with a Learn more link (inline). |
| `5` | Two-line card: bold headline with the wordmark, trust line and Learn more underneath. |
| `6` | Benefits tile for the cart: logo and chevron on top, "Pay in 4 payments of **[symbol] 300**" underneath; the whole tile opens the popup. |

The headline plan is the first entry in the API's `plans` array; Qasimha decides the order.

#### Custom template (`inline-type="0"`)

Put your own markup inside the element and mark the nodes to fill with `data-qasimha`:

```html
<qasimha-widget type="summary" amount="1200" inline-type="0">
  أو <span data-qasimha="instalments"></span> دفعات ×
  <span data-qasimha="instalment-amount"></span>
  <button type="button" data-qasimha="learn-more">المزيد</button>
</qasimha-widget>
```

| `data-qasimha` | Filled with |
|---|---|
| `instalments` | Number of instalments. |
| `plan` | Localised plan phrase, e.g. `4 دفعات شهرية` / `4 monthly payments`. |
| `instalment-amount` | Symbol + amount node (inline styles, `dir="ltr"`). |
| `first-instalment-amount` | Symbol + first instalment. |
| `total` | Symbol + total payable. |
| `fees` | Symbol + fees including VAT. |
| `learn-more` | A click opens the popup. |

The whole element is hidden when there are no plans, so the template never shows without data.

### `<qasimha-widget type="card-snippet">`

Static card for the payment-method list. No API call. `type="card-snippet"` is **Required** to
get this card; the attributes `title`, `sub-title` and `lang` are **Optional** and override the
default copy. "Learn more" opens the popup without the plan table.

### `<qasimha-widget type="faq">`

Six-question accordion (`<details>`), no API call, copy from the i18n bundle. `type="faq"` is
**Required** to get it; `lang` is **Optional**.

## JavaScript API

```js
window.QasimhaWidget.refresh(); // Promise<void>; re-reads the config, re-renders every element
window.QasimhaWidget.version;   // '0.1.0'
document.querySelector('qasimha-widget').whenRendered(); // Promise<void>, handy in tests
```

Attribute changes (`amount`, `inline-type`, `lang`, `type`, `title`, `sub-title`) re-render the
element on their own.

## Data

`GET {apiBaseUrl}/api/v1/widget/plans?amount=1200.00&currency=SAR&lang=ar` with header
`X-Public-Key: pk_…`, sent with `credentials: 'omit'`, `mode: 'cors'`, and a 5 s timeout.
Responses are cached in memory per (host, key, amount, lang) for the page lifetime; concurrent
requests for the same key are de-duplicated, so ten badges for the same price cost one request.

Expected envelope:

```json
{
  "success": true,
  "code": "OK",
  "data": {
    "merchantName": "Demo Store",
    "currency": "SAR",
    "minAmount": 100,
    "maxAmount": 20000,
    "plans": [
      {
        "instalments": 4,
        "frequency": "monthly",
        "instalmentAmount": 300,
        "firstInstalmentAmount": 300,
        "lastInstalmentAmount": 300,
        "feesIncludingVat": 0,
        "totalPayable": 1200,
        "shariaCompliant": true
      }
    ]
  }
}
```

### Fail closed

The element renders nothing (empty shadow root, `hidden` attribute) and never a computed or
fallback number when any of these holds:

- config invalid (key, country, `apiBaseUrl`);
- `amount` attribute malformed or zero;
- network error, timeout, or non-2xx status;
- `success` is not `true`, `currency` is not `SAR`, `plans` missing or empty;
- `amount` outside `[minAmount, maxAmount]`;
- unknown `type`.

Failures are not cached, so the next `refresh()` or attribute change retries.

## Rendering rules

- Money is always the Saudi riyal **symbol** (inline SVG, `currentColor`, `aria-label="SAR"`)
  to the **left** of the number, inside a `<span dir="ltr">`, in Arabic and English alike. The
  word ريال, the codes SAR/SR and U+FDFC never appear as visible text.
- Latin digits in both languages, thousands separator, two decimals only when the halalas are
  non-zero: `1,200`, `300.50`.
- Arabic renders with `dir="rtl"` on the shadow root container; English with `dir="ltr"`.
- The brand fonts are the only extra request (see Brand fonts); the logo and icons are inline SVG,
  so the widget loads no images or stylesheets.
- Nodes are built with `createElement`/`textContent`; `innerHTML` is never used, and a test
  greps the source to keep it that way.

## Brand fonts

The widget uses Qasimha's typefaces, **Outreque** (Latin) and **Zanjabeel** (Arabic), registered on
the page as `Qasimha Outreque` / `Qasimha Zanjabeel` so a store's own fonts are never replaced. It
loads them from `fonts/` beside the bundle (or `fontsUrl`): `Outreque-{Regular,Medium,Bold,Black}.woff2`
and `Zanjabeel-{Regular,Medium,Bold,Black}.woff2`. When the files are not there, the widget falls
back to the system font and nothing else changes.

**The font files are not in this repository or in the package.** If Qasimha supplies them to you,
place the eight `.woff2` files in a `fonts/` folder beside the script (or point `fontsUrl` at
them). Without them, or with `fonts: false`, the widget uses the system font. When building from
this repository, `.woff2` files copied into `widget/fonts/` are placed in `dist/fonts/` by
`npm run build`.

## Popup

In-shadow modal (`role="dialog"`, `aria-modal`, focus trap, Esc / overlay click / close button,
focus returned to the trigger; no iframe):

- a header bar, "Easy monthly instalments", with the close button;
- the hero: the logo, "Split it, your way" and "Pay as low as [symbol] X a month";
- the payment plans as cards ("[symbol] 306.25/mo · No fees" and an "N payments" tag); the selected
  card's schedule is shown underneath (instalment, due date, amount, fees, total);
- "How it works?" in four steps;
- "Why Qasimha?" (Sharia-compliant when the plans are, verified with Nafath, fees shown up front), the
  payment-method note and the disclosure.

The dialog uses `position: fixed`; an ancestor with `transform`, `filter` or `contain` on the
host page changes its containing block — place the element outside such ancestors.

## Accessibility

Keyboard operable throughout (links are `<button>`s, FAQ uses native `<details>`, tabs follow
the WAI-ARIA tab pattern with arrow keys), visible focus rings, colour contrast ≥ 4.5:1 with
the default tokens, `prefers-reduced-motion` disables the popup animation.

## Security and CSP

- No cookies, no `localStorage`/`sessionStorage`, no third-party requests, no `eval`, no inline
  event-handler attributes, no `postMessage`, no iframe. The network calls are the plans endpoint
  above and, when hosted, the brand font files beside the bundle.
- Content Security Policy, with the script and fonts served from your own site:

  ```
  script-src  'self';
  font-src    'self';                        # only when the brand fonts are hosted
  connect-src https://api.qasimha.com;       # https://api-uat.qasimha.com for test keys
  ```

  Styles live in the shadow root via `adoptedStyleSheets` (a `<style>` element fallback exists
  for browsers without constructable stylesheets, which needs `style-src` to allow it — set
  `style-src 'unsafe-inline'` only if you must support those browsers).
- The widget holds only the merchant's publishable key. No card data, no consumer data: a
  merchant embedding it stays in PCI DSS SAQ-A scope.
- The bundle is minified, not obfuscated; each build writes its SRI hash beside it. Load it with
  `integrity` so a modified file is refused.

## Styling hooks

CSS custom properties on the host element: `--qw-primary`, `--qw-on-primary`, `--qw-text`,
`--qw-muted`, `--qw-border`, `--qw-bg`, `--qw-surface`, `--qw-radius`, `--qw-font-size`,
`--qw-scale`. Classes inside the shadow root for the `css` hook: `.qw-badge`, `.qw-pill`,
`.qw-mark`, `.qw-line`, `.qw-sub`, `.qw-link`, `.qw-money`, `.qw-riyal`, `.qw-compact`,
`.qw-card2`, `.qw-snip`, `.qw-faq`, `.qw-overlay`, `.qw-dialog`, `.qw-table`, `.qw-steps`.

## Wording

All text (FAQ, disclosure, popup, card snippet) is provided by Qasimha in `src/i18n.ts`, in Arabic
and English. It may be revised before the first production release; take a new build to pick up
changes. The trust line `بدون فوائد · متوافق مع الشريعة` / `Interest-free · Sharia-compliant` is
shown only for plans flagged `shariaCompliant: true`.

## Browser support

ES2019 output: Chrome/Edge 79+, Firefox 63+, Safari 12.1+ (custom elements, Shadow DOM,
`fetch`, `AbortController`). Constructable stylesheets are used when available with a `<style>`
fallback.

## Development

```
npm ci
npm run typecheck   # tsc --noEmit
npm run lint        # eslint (bans innerHTML, storage, eval, postMessage in src/)
npm test            # builds, then vitest + happy-dom
npm run build       # dist/qasimha-widget.js + dist/qasimha-widget.js.sri
npm run demo        # builds, then serves the demo on http://127.0.0.1:4310
```

`demo/index.html` is a sample product page (Arabic, toggle to English) with the summary badge,
the card snippet, the FAQ and a gallery of every inline type. `demo/mock-server.mjs` answers
`/api/v1/widget/plans` for `pk_test_` keys with four monthly instalments split the way
Qasimha splits them (the regular instalment rounded half up, the last one balancing the total),
min 100, max 20 000. `?lang=en` and `?open=1` preset the language and open
the popup. Reference screenshots are in `demo/screenshots/`.
