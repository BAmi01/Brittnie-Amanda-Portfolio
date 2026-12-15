# Brittnie Amanda — Portfolio

An editorial, magazine-style personal portfolio for Brittnie Amanda, Project Manager. The page is organized like a manila file folder, with folder-tab navigation, an interactive career timeline, and expandable case study cards.

**Live site:** `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/` *(replace after deploying)*

## Features

- Folder-tab navigation that smooth-scrolls to each section
- Cover, About, Timeline, Case Studies, Skills and Contact sections
- Interactive timeline with one marker per employer; each opens a spread linking to its case studies
- Case study cards that lift on hover and expand to show the full summary, responsibilities, tools and events
- Count-up animation for the two real stats (72% and 20%)
- Fade-in sections, wiggling stickers, light and dark mode support
- Responsive layout for desktop and mobile

## Tech

A single self-contained `index.html` file with inline HTML, CSS and JavaScript. No build step, no dependencies, and no external images (photos are embedded in the file). The only external resource is Google Fonts (Instrument Serif and Quicksand), which falls back to system fonts if offline.

## Run locally

Open `index.html` in any browser. No server needed.

## Deploy with GitHub Pages

1. Push `index.html` and this README to a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute or two, the site is live at the URL shown on that page.

## Editing the content

All text content lives in one `DATA` block at the top of the `<script>` section in `index.html`. Update it without touching the layout:

| What | Where in `DATA` |
| --- | --- |
| Name, role, tagline, bio | `name`, `role`, `tagline`, `bio` |
| Email and LinkedIn | `email`, `linkedin` |
| Employers and timeline | `employers[]` |
| Projects and case studies | `employers[].projects[]` |
| Certifications, methods, core skills, tools | `skills` |

For a project with a real number, use a `stat` entry (`n`, `suffix`, `cap`). For a text-only result, use `result`.

## Photos

The cover and About photos are embedded directly in `index.html` as image data, so the file works on its own. To replace one, find the `<img>` inside the matching `<div class="frame">` and swap its `src`. Because that data is long, the simplest option is to ask Claude to swap the photo for you.

## Project structure

```
.
├── index.html   # the entire portfolio
└── README.md
```

## License

© Brittnie Amanda. All rights reserved. *(Change this line if you want to use an open-source license.)*
