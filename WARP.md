# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Commands

This project is a static HTML/CSS résumé template with no build step, package manager, linter, or test suite configured.

- **Preview the résumé**
  - Open `index.html` directly in a browser to view the page.
- **Optional: run a simple local HTTP server** (not required, but useful if you prefer a local URL)
  - From the repo root, for example:
    - Python (if available): `python -m http.server 8000`
  - Then open `http://localhost:8000/index.html` in your browser.

If additional tooling is added later (e.g., npm scripts, linters, tests), update this section with the canonical commands.

## Project structure and architecture

### High-level overview

- The site is a **single-page résumé/CV** implemented with plain HTML (`index.html`) and CSS (`styles.css`).
- There is **no client-side framework**, build system, or backend; everything is rendered by the browser directly from static files.
- Content is organized into clearly separated résumé sections (Summary, Experience, Projects, Skills, Education, Contact) to make it easy to customize.

### HTML layout (`index.html`)

- Uses **semantic HTML**:
  - `<header class="site-header">` contains the candidate's name, tagline, and a contact list (email, LinkedIn, GitHub, location).
  - `<main class="container">` holds the primary résumé content as a sequence of `<section>` elements.
  - `<footer class="site-footer">` shows a copyright line and dynamically inserts the current year.
- **Sections inside `<main>`** (each with `class="card"`):
  - **Summary** – short introductory paragraph about the candidate.
  - **Experience** – one or more `<article class="item">` blocks, each with a heading, job metadata, and bullet list of achievements.
  - **Projects** – similar `item` articles for personal or professional projects, including links to source and live demo.
  - **Skills** – a `skills-grid` layout that groups skills under headings like Languages, Frameworks, Tools using pill-style lists.
  - **Education** – education history with degree, institution, dates, and optional extra details.
  - **Contact** – guidance on how to reach out (email, LinkedIn).
- The **only JavaScript** is an inline script in the footer that sets the `#year` span to the current year.

### Styling and layout (`styles.css`)

- **Design tokens** in `:root` define the visual theme:
  - Background colors, elevated card background, subtle borders.
  - Text and muted text colors.
  - Accent color and soft accent background.
  - Pill background and the primary sans-serif font stack.
- **Global styles**:
  - Resets margin/padding on `html, body` and enables border-box sizing for all elements.
  - Sets a radial gradient background, base text color, and smooth font rendering.
  - Styles links with the accent color and underline on hover.
- **Layout primitives**:
  - `.container` constrains content to a max width and centers it horizontally.
  - `.site-header` uses a border, gradient background, and blur effect to create a distinct top bar.
  - `.header-content` is a flex container aligning name/tagline on the left and the contact list on the right.
  - `.contact-list` is a vertical list aligned to the right on larger screens.
- **Card and item layout**:
  - `.card` defines the look of each résumé section: rounded corners, gradient background, border, padding, and drop shadow.
  - `.card h2` uses uppercase, letter-spacing, and a muted color to differentiate section headings.
  - `.item` represents individual jobs, projects, or education entries; adjacent items are visually separated by a dashed border and spacing.
  - `.item-header` is a flex row that distributes title/company on the left and dates/location on the right.
  - `.meta` styles secondary text such as roles, dates, and locations.
  - Bullet lists inside `.item` are spaced compactly.
- **Skills layout**:
  - `.skills-grid` uses CSS grid with `auto-fit` to responsively arrange skill categories.
  - `.pill-list` renders each skill as a pill with rounded borders and a subtle outline.
- **Footer**:
  - `.site-footer` mirrors the header with a subtle border, dark background, blur, and smaller muted text.

### Responsiveness

- A media query at `max-width: 720px` adjusts key layouts for mobile:
  - `.header-content` and `.item-header` switch to a column layout with left alignment.
  - `.contact-list` aligns to the left instead of right.
- Combined with the grid and flex layouts, this keeps the résumé readable and visually balanced on narrow screens.

### How to extend or modify

- To customize **content**, edit the relevant sections in `index.html` (name, links, experience, projects, skills, education, and contact text).
- To customize **visual design**, change the CSS variables in `:root` (colors, fonts) or adjust specific class rules in `styles.css`.
- If you later introduce a build pipeline, JS framework, or additional assets, document the new structure and commands here so future Warp agents can use them correctly.
