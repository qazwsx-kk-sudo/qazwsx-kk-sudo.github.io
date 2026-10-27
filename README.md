# GitHub Homepage

This is the source for a personal homepage published with GitHub Pages.

## How to preview it

1. **Locally (no server needed):** double-click `index.html` to open it in a browser.
2. **Locally (optional, with a tiny server):**
   ```bash
   # from this folder
   python -m http.server 8000
   # then open http://localhost:8000
   ```

## Before publishing

- Replace the placeholder name and intro in `index.html` with your own content.
- Create a **public** repository named `<your-username>.github.io` on GitHub.
- Put `index.html` at the repository root, commit and push it.
- Enable **GitHub Pages** in the repository's **Settings → Pages**, source `main` branch / root.
- Your site will be live at `https://<your-username>.github.io/`.

## Files

- `index.html` — the homepage (single page, no dependencies).
