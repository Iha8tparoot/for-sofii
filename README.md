# A Little Bouquet for Sofii

An original, English-language interactive bouquet and letter experience.

## Features
- Seven selectable pixel-inspired bouquet designs, each with an English meaning and short story.
- Personalizable recipient, sender, and letter (pre-filled for Sofii and signed Isda).
- Shareable gift links: the gift data is encoded into the URL fragment, so no database, account, or server is needed.
- Animated reveal with floating petals and a letter.
- Save a flower-card PNG.

## Run locally
Open `index.html` in a modern browser. For local development, a simple static server is also fine:
`python -m http.server 8000`

## Publish with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** as the source.
3. The included workflow deploys the static site on pushes to `main`.
4. After the workflow finishes, the site URL appears in Settings → Pages.

## Privacy
The recipient, sender, flower choice, and message are stored in the URL fragment after `#gift=`. URL fragments are not sent to the web server in ordinary HTTP requests, but anyone who has the complete link can read the gift contents. Avoid putting sensitive information in the letter.

This is an independent implementation with original layout, code, and artwork. It is inspired by the general idea of sending a bouquet with a personal note; it does not include the source code or assets from the Pixel Bouquet repository.
