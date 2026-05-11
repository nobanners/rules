# NoBanners Rules

CMP rule list for the [NoBanners](https://github.com/nobanners/nobanners) browser extension.

Each file in `rules/` covers one consent management platform (CMP). When NoBanners loads, it bundles these rules and uses them to find and click the reject button on cookie consent banners.

## Covered CMPs

| File | CMP | Notes |
|------|-----|-------|
| `onetrust.json` | OneTrust | ~13% of EU sites |
| `cookiebot.json` | Cookiebot | ~8% of EU sites |
| `cookieyes.json` | CookieYes | ~17% of EU sites |
| `cookie-control.json` | Cookie Control (Civic UK) | ~11% of EU sites |
| `trustarc.json` | TrustArc | Requires iframe traversal |
| `usercentrics.json` | Usercentrics | Shadow DOM |
| `quantcast.json` | Quantcast | |
| `didomi.json` | Didomi | |

## Contributing a rule

See [CONTRIBUTING.md](CONTRIBUTING.md) for a step-by-step guide — no programming experience required.

The short version: open DevTools, find the reject button's CSS selector, copy the rule template, open a PR.

## Rule format

All rules use NoBanners Rule Format v1.0. Key fields:

```json
{
  "format_version": "nobanners-1.0",
  "name": "CMPName",
  "detectCMP": [{ "exists": "#banner-container" }],
  "detectPopup": [{ "exists": "#banner-container" }],
  "prehideSelectors": ["#banner-container"],
  "optOut": [
    { "click": "#reject-button" }
  ],
  "fallbackHide": true
}
```

Format is inspired by DuckDuckGo autoconsent but maintained independently. v1.x changes maintain backwards compatibility.

## License

GPL-3.0-or-later
