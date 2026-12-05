# Sahasra Shield — static website

Fully static site. No build step, no backend, no JavaScript dependencies.

## Files
- `index.html` — the whole site (single page, anchor navigation)
- `styles.css` — all styles
- `shield-mark.svg` — logo mark / favicon
- `assets/dr-trivikram-reddy.jpg` — ADD THIS: portrait photo of Dr. Trivikram Reddy.
  The "Our Doctor" section shows an initials placeholder until this file exists;
  drop the photo in (4:5 portrait crop works best) and it appears automatically.

## Run locally
Open `index.html` in any browser, or serve the folder:

    python3 -m http.server 8000
    # then open http://localhost:8000

Fonts load from Google Fonts; the site still works offline with system fonts.

## Host it (free options)
- **GitHub Pages**: Settings → Pages → Deploy from a branch → `main` / root.
  The site will appear at `https://<username>.github.io/sahasra-shield-site/`.
- **Netlify / Vercel**: drag this folder onto their dashboard, or "import from GitHub".
- Any ordinary static hosting works too — just upload all files keeping the folder structure.

## Before public launch
- Replace the WhatsApp click-to-chat number if a dedicated business number is set up
  (currently +91 96060 63711).
- The "Stories of trust" section quotes verbatim excerpts from public Google reviews
  with the reviewers' displayed names. Confirm you have consent, or remove that
  section, before launch.
- Finalise the full street address (currently "Varthur Main Road, Bengaluru 560087").
