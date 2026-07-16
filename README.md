# Image Extraction Lab

Image Extraction Lab is a browser-first utility for extracting images from files and pages.

This standalone project was split out from the FlipGear Studios site so it can have its own public repository, README, issue history, releases, screenshots, and deployment workflow.

## Current Form

- Static HTML app
- Runs directly in the browser
- No login required
- No backend required for the current static version

## Local Use

Open `index.html` directly in a browser, or serve this folder with any static server.

Example:

```powershell
python -m http.server 8091 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8091/
```

## Publishing Checklist

- Add screenshots or a short demo GIF
- Decide repo visibility
- Add a license if the source is meant to be reused
- Create the GitHub repository
- Push this local repo
- Add the published repo URL back to `scripts.js` in the FlipGear Studios site as `sourceUrl`

