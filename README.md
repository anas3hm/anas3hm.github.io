# Anas Aidaros — Personal Portfolio

A static, professional digital portfolio for **Anas Aidaros Hasan Mohammed**, a fifth-level Biomedical Engineering student at Sana'a University, built for GitHub Pages.

**Live site:** https://anas3hm.github.io
**Repository:** https://github.com/anas3hm/anas3hm.github.io

## Overview

The site presents an academic and professional identity centered on Biomedical Engineering, Medical Technology and Engineering, alongside practical experience in production, warehouse operations, supervision and HR administration. It includes:

- Hero / profile introduction
- About Me with key facts and education history
- Skills grouped by category (Biomedical Engineering, Technical Tools, Programming & Automation, Operations & Manufacturing, Leadership & Administration, Areas of Interest)
- Professional and volunteer experience timeline
- Projects section (placeholder cards, ready to be updated)
- CV download
- Contact section with social and messaging links

## Technologies used

- HTML5 (semantic structure)
- CSS3 (custom properties, CSS Grid/Flexbox, no framework)
- Vanilla JavaScript (no libraries): mobile menu, smooth scroll, scroll-reveal, back-to-top, active nav state
- Google Fonts: Space Grotesk (display) and Inter (body)

No build step, no external UI frameworks — the site is fully static and loads fast.

## Folder structure

```
anas3hm.github.io/
├── index.html
├── style.css
├── script.js
├── README.md
├── Anas_Aidaros_CV.docx
└── assets/
    ├── profile.png
    └── favicon.svg
```

## Updating content

- **Profile photo:** replace `assets/profile.png` with a real photo (keep the same filename, or update the `src` in `index.html`).
- **CV:** replace `Anas_Aidaros_CV.docx` with the real CV file (keep the same filename, or update the `href` in `index.html`).
- **Projects:** edit the three `.project-card` blocks inside the `#projects` section in `index.html` as real projects become available.

## Deploying to GitHub Pages

1. Create a repository named `anas3hm.github.io` under the `anas3hm` GitHub account.
2. Push all the files in this folder to the `main` branch, with `index.html` in the repository root:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/anas3hm/anas3hm.github.io.git
   git push -u origin main
   ```
3. In the repository settings, go to **Settings → Pages** and confirm the source is set to the `main` branch, root folder (this is automatic for a `username.github.io` repository).
4. The site will be published at **https://anas3hm.github.io**.

## Notes

- The site is intentionally built without a build tool or package manager, so it can be uploaded directly to GitHub Pages with no compilation step.
- All content reflects the subject's real, current academic status (fifth-level Biomedical Engineering student, not yet graduated) and only the experience, education and links explicitly provided.
