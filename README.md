# Álvaro Rodríguez Mesa — Personal Portfolio

A recruiter-focused personal website in professional English, built with semantic HTML, CSS and vanilla JavaScript. No build step, framework or package installation is required.

## Files

- `index.html` — complete responsive portfolio.
- `assets/Alvaro_Rodriguez_Mesa_CV_EN.pdf` — downloadable English CV.

## Preview locally

Open `index.html` in a modern browser. Keep the `assets` folder next to the HTML file so the CV download works.

## Publish with GitHub Pages

1. Create a **public** GitHub repository named exactly `alvarorome.github.io`.
2. Upload the contents of this folder (`index.html`, `README.md` and `assets/`) to the repository root.
3. Go to **Settings → Pages**. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. After the first deployment, the site should be available at `https://alvarorome.github.io/`.

## Profile image behaviour

The page first loads the public GitHub avatar for `alvarorome`, retries through GitHub's avatar CDN and then a secondary avatar resolver. If all image services are unavailable, a designed initials treatment appears automatically and the profile card still links to GitHub. For the most reliable long-term hosting, place a copy of your preferred professional headshot in `assets/` and point the image element to that local file.

## Add to LinkedIn

On LinkedIn, use **Add profile section → Recommended → Add featured → Add a link** and add `https://alvarorome.github.io/` with the title **Personal Portfolio | AI, Data Science & Engineering**.

## Before publishing

Review the public CV PDF and confirm that you are comfortable exposing the contact details it contains. Keep role availability and project descriptions up to date.

## Stack

HTML5 · CSS3 · Vanilla JavaScript · Responsive layout · Accessibility landmarks · JSON-LD structured data
