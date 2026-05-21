# Enactus JOOUST Website

A modern, responsive, static website for Enactus JOOUST built with HTML5, Tailwind CSS (CDN), vanilla JavaScript, AOS, Swiper.js, and Chart.js. Designed for GitHub Pages and local `file://` viewing.

## Tech Stack
- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript
- AOS (Animate On Scroll)
- Swiper.js
- Chart.js (CDN)

## Folder Structure
```
/
│── index.html
│── about.html
│── projects.html
│── events.html
│── team.html
│── join.html
│
├── /assets/
│   ├── /css/styles.css
│   ├── /js/main.js
│   ├── /images/
│   └── /videos/
│
├── /data/
│   ├── projects.json
│   ├── events.json
│   ├── team.json
│   └── partners.json
│
├── README.md
├── .gitignore
└── .nojekyll
```

## GitHub Pages Deployment
1. Push the repository to GitHub.
2. In repository settings, enable GitHub Pages and set the source branch (e.g. `main` / `master`). The site root is the repository root — files must not be nested in a subfolder.
3. Ensure `.nojekyll` is present at the repo root (included) so GitHub Pages serves all files and directories without Jekyll processing.
4. Wait for the deployment to complete, then visit `https://<username>.github.io/<repo-name>/` (use `https://<username>.github.io/<repo-name>/index.html` if the root URL shows a directory listing instead of the homepage).

## Updating Content (JSON Only)
All dynamic content is loaded from `/data/*.json` with a JavaScript fallback for `file://` usage. Update the JSON files and reload the page.

### Add a project
Append a new object in `data/projects.json`:
- `id`, `name`, `category`, `status`, `shortDescription`
- `problem`, `solution`, `impact`, `images`, `testimonials`

### Add an event
Append a new object in `data/events.json`:
- `status: "upcoming"` or `"past"`
- `date` should be an ISO format string (e.g. `2025-11-15T10:00:00`)

### Add a team member
Append a new object in `data/team.json`:
- `era: "current"` or `"past"`
- `type: "executive"` or `"department"`
- `yearServed` for past leadership

### Add a partner
Append a new object in `data/partners.json`:
- `tier: "Gold"`, `"Silver"`, or `"Bronze"`
- `logo` image path or URL

## Notes
- The site is fully static and works offline when opened via `index.html`.
- Asset paths are all relative to the repo root (`assets/images/*`)—no `../` traversal is used.
- Set the GitHub Pages source branch to the branch where this repo lives; do **not** nest the site files in a subfolder.
