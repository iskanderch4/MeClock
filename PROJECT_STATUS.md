# MeClock project status

## Google Search Console
- The GitHub Pages site has been verified in Google Search Console.
- The homepage URL `https://iskanderch4.github.io/MeClock/` was submitted for indexing.
- The sitemap `https://iskanderch4.github.io/MeClock/sitemap.xml` was submitted and Google Search Console later showed it as successfully processed without errors.
- A URL inspection previously showed that the homepage URL was available in Google's index.
- Google search result appearance and snippets may take time to refresh; do not claim that rankings or a specific search result are guaranteed.

## Important SEO files
- `index.html`: Google site verification meta tag, title, description, canonical URL, Open Graph tags, and WebApplication structured data.
- `robots.txt`: allows crawling and points to the sitemap.
- `sitemap.xml`: contains the GitHub Pages homepage URL.

## Current app features
- 18 selectable gradient wallpapers and user-uploaded wallpaper.
- 8 interface languages: Russian, English, Uzbek, Spanish, German, Turkish, French, Arabic.
- 15 clock type styles.
- Large stable clock digits with no digit-jitter animation.
- Stopwatch, weather via Open-Meteo, adjustable display time.
- Installable PWA with standalone display, app icons, and service-worker caching.

## Development notes
- Keep the Google verification meta tag in `index.html`.
- Keep the canonical URL pointed to the GitHub Pages homepage.
- Do not remove `manifest.webmanifest`, `sw.js`, `robots.txt`, or `sitemap.xml`.
- Preserve the large steady clock and all 18/8/15 settings counts when updating the design.
