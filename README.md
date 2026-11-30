# Arian Eskandari — Portfolio

Personal portfolio website built with **HTML, CSS, and vanilla JavaScript**, designed to be hosted on GitHub Pages.

## Live site

After deployment, the site will be available at:

`https://YOUR_GITHUB_USERNAME.github.io/arian-portfolio/`

If you rename this repository to `YOUR_GITHUB_USERNAME.github.io`, it can be served from the root domain instead.

## Run locally

No build tools or package installation are required.

1. Clone the repository.
2. Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

3. Visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions**.
4. The included workflow deploys the site on every push to `main`.
5. When the workflow finishes, find the published URL under **Settings → Pages**.

## Before publishing

Search the project for these placeholders and replace them:

- `YOUR_GITHUB_USERNAME`
- `YOUR_LINKEDIN_USERNAME`
- `YOUR_EMAIL@example.com`
- `YOUR_DATA_WAREHOUSE_REPO`
- `YOUR_FAIRNESS_REPO`
- `YOUR_SECOND_BRAIN_REPO`
- `Organization name intentionally omitted`
- `Add dates`

Review every project description and link. Keep employer-owned code, internal datasets, credentials, and infrastructure details private.

## Structure

```text
arian-github-portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── assets/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
├── profile-readme/
│   └── README.md
├── index.html
└── README.md
```

## Customization

- Edit content in `index.html`.
- Edit colors, spacing, and responsive styles in `assets/css/style.css`.
- Edit navigation behavior in `assets/js/main.js`.
- Use `profile-readme/README.md` as the starting point for the special GitHub profile README repository.

## License

Choose a license before making reusable source code public. The portfolio content and personal information are intended for the portfolio owner.
