# Portfolio — Nicole Sparks

Design portfolio built from resume experience, hosted on GitHub Pages.

## Live Site

https://nicsparks.github.io/portfolio-night/

## What's Inside

- **Selected Work** — case studies from Lights Camera Action Photobooth, freelance, Accenture, and Lewis & Clark
- **Skills** — design, marketing, tools, and soft skills drawn from actual experience
- **Print-ready CSS** — can export to PDF directly from the browser
- **No external dependencies** — single HTML file, fast load

## Project Structure

```
.
├── index.html          # Single-page portfolio
└── .github/
    └── workflows/
        └── quality-security.yml   # HTML structure, secret scan, file size check
```

## Quality & Security Checks

GitHub Actions runs on every push and PR to `main`:

| Check | Purpose |
|---|---|
| HTML structure | Validates DOCTYPE, `<html>`, `<head>`, `<body>`, `<title>` |
| Secret scan | Catches API keys, passwords, tokens before they go live |
| File size | Warns if portfolio exceeds 500KB |

## Adding Case Studies

Edit `index.html` directly:

1. Open the file in your editor
2. Add a new `.project` block inside the `.project-list` section
3. Include a clear title, context line, and 2-3 bullet points
4. Commit and push to `main` — Pages auto-publishes

## Tech Stack

- HTML5
- Vanilla CSS (no frameworks)
- GitHub Pages for hosting

## Repo

https://github.com/NicSparks/portfolio-night
