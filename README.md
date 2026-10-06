# DavidTilman.github.io

Source for my personal portfolio site, served by GitHub Pages at
**https://davidtilman.github.io**.

## What's on it

- About, education, experience and certifications
- Featured projects
- Skills, with a live **lines-of-code by language** panel
- Contact links (GitHub, LinkedIn, email)

## How it's built

The whole site is a single static `index.html` — inline CSS and vanilla
JavaScript, no framework and no build step. Fonts (JetBrains Mono and Silkscreen)
come from Google Fonts.

- **Scroll reveal** — sections fade in with an `IntersectionObserver`.
- **Language stats** — the page calls the GitHub REST API for my public
  repositories (excluding this one) and their language byte counts, converts bytes
  to an approximate line count using per-language bytes-per-line estimates, and
  renders a bar per language. Results are cached in `localStorage` for an hour to
  stay well under the unauthenticated API rate limit.

## Local preview

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server
```

Pushing to `main` publishes the site.
