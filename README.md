# T7 News Desk — Phase 3

Fresh standalone Phase 3 build. Phase 1 and Phase 2 source files are intentionally not used.

## Features
- Responsive Bangladesh-first news homepage.
- Featured stories, latest news, breaking ticker and category navigation.
- Category pages, article view and keyword search.
- News Studio: create, edit and delete stories.
- Bangla and English headline fields, category, publication date, summary, full story, image URL, source, reporter and breaking flag.
- JSON import/export and browser-local storage.

## Run
Open index.html in a modern browser. No build step is required.

## Publishing
News Studio stores changes in this browser only. Export JSON from News Studio, replace data/news.json with that array, then commit and push to publish to all visitors. Shared multi-user publishing needs a backend and is not included yet.

## GitHub Pages
Repository Settings → Pages → Deploy from a branch → main → /(root).

## Later phases
Live TV/channel management, community features, server-side accounts, automated news ingestion and moderation are not included in Phase 3.
