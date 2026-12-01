# T7 News Desk — Phase 3

Standalone Phase 3 build; earlier phase source files are not required.

## Features
- Responsive Bangladesh-first homepage with featured stories, latest news and breaking ticker.
- Category pages, article view and keyword search.
- News Studio for creating, editing, deleting and importing/exporting stories.
- Published feed loads from `data/news.json`; local browser edits are merged over published stories.
- Bangla and English headline fields, category, publication date, summary, full story, image URL, source, reporter and breaking flag.

## Preview
Open `index.html` in a modern browser. If opened directly as a local file, the published JSON fetch may be blocked by the browser; local News Studio still works. GitHub Pages serves the feed correctly.

## Publish
1. Open News Studio and export JSON.
2. Replace `data/news.json` with the exported JSON array.
3. Commit and push to `main`. GitHub Actions will run a JavaScript/JSON check and deploy the static site to GitHub Pages.

News Studio currently stores edits in the current browser. It does not write to GitHub automatically. A shared editor/database requires a later backend phase.

## Enable GitHub Pages once
Open repository Settings → Pages → Build and deployment → Source: **GitHub Actions**. The included workflow handles later deployments.

## Not included yet
Live TV/channel management, public user accounts, T7 Adda, moderation, server-side publishing and automated external news ingestion.
