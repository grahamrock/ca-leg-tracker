# California Legislature AI Tracker (2027-28)

A single static page that reads a Google Sheet and shows every California legislator's AI engagement and regulatory stance.

- `index.html`: the whole site (HTML, CSS and JavaScript in one file)
- `robots.txt`: asks search engines not to index the site

## How data flows

Google Sheet (Members + Actions tabs) → Google's CSV endpoint → `index.html` in the visitor's browser.
Edits to the sheet appear on the site within about 5 minutes. No rebuild or redeploy is needed.

The sheet must be shared as **Anyone with the link → Viewer**. To point the site at a different sheet, change `SHEET_ID` near the top of the script in `index.html`.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (it can be public; private repos need a paid plan for Pages).
2. Upload `index.html`, `robots.txt` and this README (Add file → Upload files), then commit.
3. Go to Settings → Pages. Under "Build and deployment", set Source to "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute, the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Editing rules for the team

See the README tab inside the Google Sheet. Don't rename tabs or column headers.
