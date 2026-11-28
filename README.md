# Software Developer Portfolio

A responsive, one-page developer portfolio built with vanilla HTML, CSS, and JavaScript. Designed for deployment through GitHub Pages.

## Before publishing

Update the following placeholders in `index.html`:

- `YOUR_EMAIL@example.com`
- `YOUR_GITHUB_USERNAME`
- `YOUR_LINKEDIN`
- Trabahope repository URL
- Capture Engine repository URL
- Python Controller repository URL

You can also add screenshots to `assets/images/` and reference them from the project cards if desired.

## Run locally

No build tools or package installation are required.

1. Clone or download this repository.
2. Open `index.html` in a browser.

For a local development server, you can use the VS Code Live Server extension or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Create a public repository named `YOUR_GITHUB_USERNAME.github.io`.
2. Push the contents of this project to the repository's `main` branch.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. After deployment, visit `https://YOUR_GITHUB_USERNAME.github.io`.

## Project structure

```text
.
├── index.html
├── assets/
│   └── images/
├── css/
│   ├── style.css
│   └── responsive.css
├── js/
│   └── main.js
└── README.md
```

## Notes

- This site is static and does not require a backend.
- The Google Fonts import requires an internet connection; the page falls back to system sans-serif and monospace fonts if unavailable.
- Review every project description and link before publishing. Only claim responsibilities and technologies you can explain and demonstrate.
