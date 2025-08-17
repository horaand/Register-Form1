
# Fantasy Register Form (HTML + CSS)

Glassmorphic register card with a spinning/pulsing flower badge and a pink‑to‑violet radial background.

## Structure
```text
fantasy-register/
├─ index.html
└─ style.css
```

## Quick Start
1) Put the HTML into `index.html` and the CSS into `style.css`.
2) Keep these in `<head>`:
```html
<link rel="stylesheet" href="style.css" />
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn&display=swap" rel="stylesheet">
```
3) Open `index.html` in your browser.

## Customize
- **Colors/gradient:** edit `body { background: radial-gradient(...); }`
- **Flower speed:** `@keyframes spin` (default `6s linear infinite`)
- **Petal pulse:** `@keyframes pulse` duration/easing
- **Glass/blur:** `.container/.flower-frame { backdrop-filter: blur(…) }`
- **Card size:** `.container { width: 320px; padding: 30px; }`

## Notes
- Fix typo in CSS font family: `sans-sesrif` → `sans-serif`.
- Inputs use semi‑transparent backgrounds; adjust readability on very dark screens.
- Motion‑sensitive? Consider adding a `prefers-reduced-motion` override.

## Troubleshooting
- **No blur?** `backdrop-filter` needs browser support; add solid fallbacks.
- **Font not loading?** Verify the Google Fonts `<link>` is present and online.

