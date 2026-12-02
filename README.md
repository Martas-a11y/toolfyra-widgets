# toolfyra-widgets

Free embeddable calculator widgets for any website — one `div`, one `script` tag, done.
Powered by [toolfyra.com](https://toolfyra.com), a collection of 700+ free online
calculators and tools that run entirely in your browser (no signup, no data upload).

## Why

- **Zero maintenance**: the calculators update on our side; your embed always works.
- **Private by design**: every tool computes client-side — nothing is sent to a server.
- **Fast**: widgets lazy-load below the fold and render inside a sandboxed iframe.
- **Free**: MIT-licensed helper; the tools themselves are free to embed.

## Quick start

```html
<div data-toolfyra="mortgage-calculator" data-height="780"></div>
<script src="https://cdn.jsdelivr.net/gh/Martas-a11y/toolfyra-widgets@main/embed.js" defer></script>
```

That's it. The helper turns every `[data-toolfyra]` div into a live calculator iframe.

## Popular widgets

| Widget | Slug |
| --- | --- |
| Mortgage (taxes, insurance, PMI) | `mortgage-calculator` |
| Paycheck — Texas | `paycheck-calculator-texas` |
| Paycheck — California | `paycheck-calculator-california` |
| Paycheck — Florida | `paycheck-calculator-florida` |
| BMI | `bmi-calculator` |
| Tip | `tip-calculator` |
| Percentage | `percentage-calculator` |
| Age | `age-calculator` |
| Compound interest | `compound-interest-calculator` |
| Loan payment | `loan-calculator` |

Browse the full catalog at [toolfyra.com](https://toolfyra.com/sitemap) — any URL slug works
as a `data-toolfyra` value.

## Options

| Attribute | Default | Description |
| --- | --- | --- |
| `data-toolfyra` | — | Tool slug from the toolfyra.com URL (required) |
| `data-height` | `720` | iframe height in pixels |

## Examples

- [`examples/mortgage-embed.html`](examples/mortgage-embed.html) — single widget
- [`examples/paycheck-embed.html`](examples/paycheck-embed.html) — two widgets on one page

Open either file directly in a browser to see the embed live.

## Attribution

Widgets are free with no attribution required. If you want to credit the project,
a link to `https://toolfyra.com` is always appreciated.

## License

[MIT](LICENSE) — the helper script. The calculators themselves are served from
toolfyra.com and remain the property of their authors.

<!-- session32-newtools -->

## New in December 2026 — 9 new free tools

- [Mixed Number Calculator](https://toolfyra.com/mixed-number-calculator.html) — Add, subtract, multiply and divide mixed numbers like 2¾ with every conversion step shown.
- [FOIL Calculator](https://toolfyra.com/foil-calculator.html) — Multiply binomials (and any polynomials) with First–Outer–Inner–Last products labelled.
- [Discriminant Calculator](https://toolfyra.com/discriminant-calculator.html) — b² − 4ac with root classification, exact radical roots, vertex and a cubic mode.
- [Gaussian Elimination Calculator](https://toolfyra.com/gaussian-elimination-calculator.html) — Solve 2×2–6×6 systems with every row operation, echelon form, rank and determinant.
- [Fourier Series Calculator](https://toolfyra.com/fourier-series-calculator.html) — a₀, aₙ, bₙ coefficients with a live partial-sum graph and coefficient table.
- [Gradient Calculator](https://toolfyra.com/gradient-calculator.html) — Slope between two points (%, angle, 1-in-X) and the ∇f gradient vector with symbolic partials.
- [Diagonal Calculator](https://toolfyra.com/diagonal-calculator.html) — Rectangle, box, screen and polygon diagonals from Pythagoras — both directions.
- [Etsy Store Name Generator](https://toolfyra.com/etsy-store-name-generator.html) — Shop-name ideas that pass Etsy's 4–20 character, no-space rules, with availability links.
- [Instagram Name Generator](https://toolfyra.com/instagram-name-generator.html) — Handle ideas rule-checked against Instagram's username limits, with fancy display fonts.

All tools run entirely in the browser — no signup, no uploads, no tracking. Full catalog: [toolfyra.com](https://toolfyra.com/) · [llms.txt](https://toolfyra.com/llms.txt) · [tools.json](https://toolfyra.com/tools.json).
