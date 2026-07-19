# bio

Single-page personal landing page. One HTML file, no framework, no build step.

## Features

- Pure HTML, no JS framework
- Renders directly from `index.html`
- Opens in any browser

## Tech Stack

| Layer | Choice |
|-------|--------|
| Markup | HTML |
| Build | None |
| Runtime | Browser |

## Quick Start

```bash
# Option 1 — open directly
open index.html         # macOS
xdg-open index.html     # Linux

# Option 2 — local server
python -m http.server 8000
# then visit http://localhost:8000
```

## Project Structure

```
.
└── index.html
```

7.4 KB single file. Inline CSS allowed.

## Configuration

None.

## Deployment

Static host: drop `index.html` on any CDN, GitHub Pages, Netlify, Vercel, S3+CloudFront. No build, no install.

## License

MIT
