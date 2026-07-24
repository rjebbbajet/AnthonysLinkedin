# Tracker Hub — Setup Guide

A single page that lists all your trackers (Excel links, Drive links, or live web trackers) so you and your client can find everything in one place.

## 1. Put this on GitHub

1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `tracker-hub`). Keep it **Public** so the page can be viewed by anyone with the link.
2. Upload `index.html` to the repo (drag and drop it in the GitHub web UI, or use `git push` if you're comfortable with git).

## 2. Turn on GitHub Pages

1. In the repo, go to **Settings → Pages**.
2. Under "Build and deployment," set **Source** to `Deploy from a branch`.
3. Set **Branch** to `main` and folder to `/ (root)`. Save.
4. Wait ~1 minute, then your site will be live at:
   `https://YOUR-USERNAME.github.io/tracker-hub/`

That link is what you send your client.

## 3. Add or update your trackers

Open `index.html`, find the `TRACKERS` array near the bottom (clearly marked with comments), and edit it. Each tracker is one entry:

```js
{
  group: "Lead Generation",              // category shown as a section header
  name: "Psychiatric Lead Gen Tracker",  // card title
  desc: "One line description.",        // short description
  url: "https://...",                   // the Excel Online / Drive / live link
  type: "excel"                          // "excel", "drive", or "live"
}
```

- To add a tracker, copy an existing `{ ... }` block, paste it before the closing `]`, and edit the fields.
- To remove one, delete its block.
- `group` controls which section it appears under — reuse the same group name to stack trackers together.

Save the file and push the change (or re-upload it on GitHub) — the live page updates automatically within a minute or two.

## Getting the right links

- **Excel file**: if it's in OneDrive/Excel Online, use **Share → Copy link**. If it's a local file only, upload it to OneDrive or Google Drive first so it has a shareable URL.
- **Google Drive**: right-click the file/folder → **Share → Copy link**. Make sure link sharing is set to "Anyone with the link."
- **Live tracker** (like a GitHub Pages tracker you've built): use its `https://...github.io/...` URL directly.
