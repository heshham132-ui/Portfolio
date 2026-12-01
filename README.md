# Hesham Hussein — Portfolio

A responsive, English-language portfolio built with HTML5 and CSS3. The root page redirects visitors to the English site, and includes a manual link as a fallback.

## Overview

The site introduces Hesham Hussein, a Front-End Developer in training, and presents his education, skills, practice projects, and contact information. Personal details that have not been provided remain as placeholders.

## Features

- Eight linked pages: home, about, projects, three project pages, contact, and resume.
- Responsive layouts and a CSS-only mobile navigation menu.
- Three practice projects with local preview images and their supplied GitHub repository links.
- Contact form that opens the visitor's email application; it does not use a hosted form service.
- Resume page with print styles. The linked CV PDF has not been supplied yet.
- No JavaScript, framework, package installation, or build step is required.

## Tech

- HTML5
- CSS3
- Poppins font loaded from Google Fonts

## Project Structure

```text
.
├── index.html
├── en/
│   ├── index.html
│   ├── about.html
│   ├── projects.html
│   ├── project-liv-dipo.html
│   ├── project-zain.html
│   ├── project-company-site.html
│   ├── contact.html
│   └── resume.html
├── css/
│   └── style.css
├── images/
│   ├── .gitkeep
│   ├── LIV-DIPO.jpg
│   ├── Zain Restaurant.jpg
│   └── 3. Company Website Builder.jpg
├── assets/
│   └── .gitkeep
├── .gitignore
├── PROJECT_BRIEF.md
└── README.md
```

`projects-source/` is excluded by `.gitignore` and is not included in the current project files.

## How to Run

1. Download or clone the repository.
2. Open the root `index.html` in a browser. It redirects to `en/index.html`; if automatic redirection is unavailable, use the manual link on that page.

There are no dependencies or build commands.

## Screenshots

These are the existing local project preview images:

![LIV-DIPO project preview](images/LIV-DIPO.jpg)

![Zain Restaurant project preview](images/Zain%20Restaurant.jpg)

![Company Website Builder project preview](images/3.%20Company%20Website%20Builder.jpg)

## Live Demo Placeholder

`[ADD_LIVE_DEMO_LINKS]` — no deployed site URL has been provided. Add a real URL here only after deployment.

## Repository Suggestion

- **Repository name:** `hesham-hussein-portfolio`
- **Description:** Responsive HTML and CSS portfolio for Hesham Hussein, featuring profile, skills, practice projects, contact, and resume pages.

## Initialize Git and Push

Create an empty repository with the suggested name on your Git hosting account, then copy its real remote URL. From PowerShell:

```powershell
cd D:\Portfolio
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin "PASTE_THE_REAL_REPOSITORY_URL_HERE"
git push -u origin main
```

Replace the remote placeholder with the URL copied from the repository you actually created. These commands are instructions only; this project has not been initialized as a Git repository or pushed.

## Deploy to Vercel

This is a static HTML/CSS site. Its `index.html` is in the repository root and redirects to `en/index.html`.

1. Push the project to a Git repository you own.
2. Sign in to [Vercel](https://vercel.com/) and choose **Add New → Project**.
3. Import the repository you created.
4. In project configuration, set **Framework Preset** to **Other** and **Root Directory** to `./`.
5. Leave the **Build Command** empty; this site has no build process. Set **Output Directory** to `.` (the project root). If Vercel proposes `public`, override it: this repository has no `public/` directory.
6. Deploy. Vercel will serve the root `index.html`, which redirects to the English homepage.
7. After deployment, open the URL Vercel provides and complete the checklist below. Do not add that URL as a live demo until it is real and verified.

No `vercel.json` or environment variables are required for the current static site.

## Post-Deployment Checklist

- Open the root URL and confirm it reaches `en/index.html`; test the manual fallback link as well.
- Visit all eight English pages and follow the primary navigation, project detail, and “Back to Projects” links.
- Check that the stylesheet and all three project images load without 404 errors.
- Confirm each page's relative links still resolve from its `/en/` path.
- Test external GitHub repository links.
- Check the contact form behavior: it opens an email application and requires a real email address in place of `[ADD_EMAIL]`.
- The CV download path points to `assets/Hesham-Hussein-CV.pdf`; add and test the real PDF before presenting the download as available.
- Replace contact and other personal placeholders only with verified details.
- Add the actual Vercel URL to the live demo field only after confirming the deployed site works.

## Author

Hesham Hussein — Front-End Developer in training.

## Contact

- Email: `[ADD_EMAIL]`
- WhatsApp: `[ADD_WHATSAPP]`
- GitHub profile: `[ADD_GITHUB_PROFILE]`
- LinkedIn: `[ADD_LINKEDIN]`
