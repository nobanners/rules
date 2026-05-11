# Contributing a rule

No programming experience required. If you can use browser DevTools, you can contribute a rule.

## Step 1 — Find the reject button

1. Visit a site with a cookie banner
2. **Do not click anything on the banner yet**
3. Open DevTools: press `F12` (Windows) or `Cmd+Option+I` (Mac)
4. Click the **Elements** tab
5. Right-click the "Reject All" or "Decline" button on the banner → **Inspect**
6. You'll see the button highlighted in the Elements panel
7. Look for an `id` attribute on the button — e.g. `id="mycmp-reject-btn"`
8. If there's no `id`, look for a unique `class` or `data-` attribute

## Step 2 — Find the banner container

Still in Elements, click up the tree from the button until you find the outermost `<div>` that wraps the entire banner. Look for a unique `id` on it — e.g. `id="mycmp-banner"`.

## Step 3 — Create the rule file

Create a new file in `rules/` named after the CMP in lowercase with hyphens:

```json
{
  "format_version": "nobanners-1.0",
  "name": "MyCMP",
  "detectCMP": [{ "exists": "#mycmp-banner" }],
  "detectPopup": [{ "exists": "#mycmp-banner" }],
  "prehideSelectors": ["#mycmp-banner"],
  "optOut": [
    { "click": "#mycmp-reject-btn" }
  ],
  "fallbackHide": true
}
```

**Special cases:**
- If the banner loads inside an `<iframe>`: add `"allFrames": true`
- If the banner uses Shadow DOM: add `"shadowRoot": true`
- If there's a secondary "confirm" click needed: add it as `{ "click": "#confirm-btn", "optional": true }`

## Step 4 — Test it

Load the extension unpacked in Chrome:
1. Go to `chrome://extensions`
2. Enable **Developer mode** (top right toggle)
3. Click **Load unpacked** → select the `dist/chrome-mv3` folder from the core repo after running `npm run build`
4. Visit the target site — the banner should disappear

## Step 5 — Open a PR

Fill out the PR template. Include at least one URL where you tested it.

---

All contributions are licensed under GPL-3.0. No CLA required.
