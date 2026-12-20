# P.P. Portfolio — Data · Systems · Intelligence

Personal portfolio of **PADJIP P.**, presenting work and interests across data analytics, business intelligence, data engineering, applied mathematics, artificial intelligence, and systems thinking.

The portfolio is built around one idea:

> Turn data into measurable insight, intelligent models, and practical solutions.

Live site: [PP-Portfolio](https://padjipp237.github.io/PP-Portfolio/ )  
GitHub profile: [@padjipp237](https://github.com/padjipp237)

---

## Table of contents

- [Overview](#overview)
- [Portfolio structure](#portfolio-structure)
- [Featured projects and research](#featured-projects-and-research)
- [Technology](#technology)
- [Repository structure](#repository-structure)
- [Run locally](#run-locally)
- [How the site works](#how-the-site-works)
- [Editing and maintenance](#editing-and-maintenance)
- [Deployment](#deployment)
- [Development roadmap](#development-roadmap)
- [Contact](#contact)

---

## Overview

This repository contains a responsive, static portfolio website. It is intentionally implemented with standard web technologies rather than a front-end framework.

The site communicates three connected dimensions of work:

1. **Technical foundation** — computer science, mathematics, programming, and quantitative problem solving.
2. **Applied work** — analytics, business intelligence, operations, sports, and technical experiments.
3. **Long-term systems** — Real AnalytIX, football mathematics research, and K9IQ.

The portfolio is both a professional introduction and a structured record of projects. Project descriptions and links are presented on the site; each linked project repository or external resource should be treated as the source of truth for its implementation details.

## Portfolio structure

The page is organized into six main navigation sections, followed by a footer.

| Section | Purpose |
|---|---|
| **Home** | Introduces the portfolio's Data → Systems → Intelligence theme and core technical areas. |
| **Journey** | Summarizes the progression from academic foundations through operations and current independent work. |
| **Projects** | Presents selected analytics, business intelligence, and technical projects. |
| **Football** | Introduces the mathematical and analytical study of football as a dynamic system. |
| **K9IQ** | Presents a concept for applying structured data to canine training, nutrition, performance, and pedigree analysis. |
| **Real AnalytIX** | Describes the broader platform connecting analytics, engineering, AI, and real-world applications. |
| **Contact** | Provides professional contact links and areas of opportunity. |

### 1. Home

The landing section establishes the portfolio's central workflow:

**Data → Analysis → Intelligence → Action**

It also identifies the main areas of focus: computer science, mathematics, data analytics, data engineering, and AI.

### 2. Journey

The timeline provides context for the experience behind the work:

- **2020 — Academic foundation:** Computer Science and Mathematics.
- **2020–2022 — Operations analytics:** Logistics performance, delivery operations, utilization, scheduling, resource allocation, and KPIs.
- **2023–2025 — Systems and operations:** Sports facility operations, coaching, coordination, and technology.
- **2025 — Transition:** Return to Cameroon and a deliberate focus on data engineering, analytics, AI, and applied systems.
- **2026 — Current direction:** Independent work connecting analytics, engineering, AI, and applied research.

The timeline is a concise professional narrative, not a substitute for a detailed CV.

### 3. Projects

The projects section groups work across several areas. Items currently represented in the page include:

| Project | Area |
|---|---|
| Health Risk Intelligence Dashboard | Data analytics and dashboarding |
| Coffee Sales Dashboard | Business intelligence |
| S&P 500 Stock Prices Analysis | Financial data analysis |
| Car Dataset Analysis | Exploratory data analysis |
| Python Analytics | Python-based analysis |
| Power BI Reports Collection | Business intelligence |
| Maven Fuzzy Factory | Business and e-commerce analytics |
| Maven Pixar Challenge | Data visualization and storytelling |
| Network Analysis Lab | Network and systems analysis |
| AI + Data Experiments | Applied experimentation |

Some project cards link to separate repositories or external resources. Follow those links for source code, datasets, methodology, and project-specific documentation.

### 4. Football mathematics intelligence

The football section frames the game as a dynamic system that can be studied with mathematics and data.

The concepts presented include:

- **Formation stability:** Measuring how consistently a team maintains its structure.
- **Network evolution:** Studying relationships and passing connections as they change.
- **Possession models:** Representing possession as a sequence of states and transitions.
- **Predictive intelligence:** Exploring how mathematical models may support analysis.

The research direction connects football analysis with areas such as network science, dynamical systems, probability, and applied mathematics. The section describes a research direction; it should not be interpreted as claiming that every proposed model is already a finished predictive product.

### 5. K9IQ

K9IQ is presented as a developing concept for data-informed canine development and performance.

Its four application areas are:

- **Training intelligence:** Organizing training sessions, behaviors, skills, and progression.
- **Nutrition analytics:** Tracking feeding patterns, food composition, body condition, and activity.
- **Performance tracking:** Connecting workload, training observations, and physical development.
- **Genetic intelligence:** Organizing pedigree and performance information for more informed long-term analysis.

The page explicitly labels K9IQ as **concept / in development**. These are intended application areas, not a claim that a complete software platform is already deployed.

### 6. Real AnalytIX

Real AnalytIX is the broader platform described by the portfolio. Its four pillars are:

1. **Analytics** — transforming raw information into measurable patterns and insights.
2. **Engineering** — building data pipelines, systems, and infrastructure.
3. **AI** — exploring intelligent models that can augment analysis and decision-making.
4. **Application** — applying technical ideas to real-world domains.

The portfolio currently highlights business analytics, football, and K9IQ as application areas, while leaving room for future systems and experiments.

---

## Technology

The website itself uses:

| Technology | Role |
|---|---|
| **HTML5** | Page structure, content, semantic sections, and links. |
| **CSS3** | Layout, typography, responsive behavior, visual styling, and transitions. |
| **Vanilla JavaScript** | Scroll-based interactions, navigation behavior, and dynamic footer year. |

There is no React, Vue, Angular, Node.js build pipeline, or package manager requirement for the current site.

The projects presented within the portfolio may use additional tools and languages. Refer to each project's own repository for its actual dependencies.

## Repository structure

The current site is intentionally small:

```text
PP-Portfolio/
├── index.html   # Page content and semantic structure
├── style.css    # Visual design, layout, and responsive rules
├── script.js    # Browser-side interactions
└── README.md    # Project and repository documentation
```

### File responsibilities

- **index.html** — contains the page sections, headings, project cards, descriptions, and external links. Section IDs are used by the navigation anchors.
- **style.css** — defines the dark visual theme, layout system, cards, timeline, responsive breakpoints, focus styles, and reduced-motion behavior.
- **script.js** — enhances the page after the DOM is ready. It does not generate the portfolio content.
- **README.md** — explains the purpose, structure, behavior, and maintenance of the repository.

## Run locally

Because this is a static site, no dependency installation or compilation is required.

### Option A — Open the file

1. Clone or download the repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.

### Option B — Run a local HTTP server

If Python is installed, open a terminal in the project directory and run:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

Stop the server with `Ctrl + C`.

A local HTTP server is useful for testing behavior in a browser environment rather than opening the file directly.

## How the site works

### Navigation

The navigation uses in-page anchors such as `#projects` and `#football`. JavaScript intercepts clicks on the primary navigation links, scrolls smoothly to the target section, and updates the URL fragment through the History API.

### Scroll reveal

The script uses the browser's `IntersectionObserver` API to add a reveal class when selected sections, cards, and timeline items enter the viewport. CSS handles the opacity and vertical movement transition.

If `IntersectionObserver` is unavailable, the script makes the affected elements visible without the reveal effect.

### Active section indicator

A second observer watches the page sections and updates the `active` class on the corresponding navigation link. This helps indicate which section is currently in view.

### Navigation background

When the page is scrolled more than 40 pixels, JavaScript adds the `scrolled` class to the navigation bar. CSS changes its background and border treatment.

### Footer year

The footer year is updated from the browser's current date, so it does not need to be manually changed each January.

### Responsive layout and reduced motion

CSS media queries adapt the layout for narrower screens, including the navigation, project grids, timeline, and contact area. The `prefers-reduced-motion` media query reduces animation for visitors whose operating system requests less motion.

## Editing and maintenance

### Update page content

1. Open `index.html`.
2. Find the relevant section using its HTML comment or section ID.
3. Edit the heading, paragraph, card, or link.
4. Keep navigation anchor targets aligned with the corresponding section IDs.
5. Preview the page at desktop and mobile widths.

### Add a project

1. Find the Projects section in `index.html`.
2. Copy an existing project card with the same intended layout.
3. Replace its title, description, category, technology labels, and destination URL.
4. Use a working repository or project URL; do not leave placeholder links.
5. Check that the card remains readable on a narrow screen.

When documenting a project, aim to explain the problem, data, method, tools, result, and limitations. Avoid presenting a planned feature as a completed deliverable.

### Change the design

1. Open `style.css`.
2. Review the CSS custom properties near the top of the file before changing repeated colors, spacing, or sizing.
3. Update the relevant component styles.
4. Check the responsive rules and reduced-motion rules after changing animations or layout.

### Change interactions

1. Open `script.js`.
2. Keep DOM-dependent code inside the `DOMContentLoaded` callback.
3. Check that selectors still match the HTML.
4. Test navigation, scroll reveal, active-section highlighting, and footer year after making changes.

### Pre-publish checklist

- [ ] All project links open the intended destinations.
- [ ] Email and professional profile links are correct.
- [ ] No placeholder text or unfinished links remain.
- [ ] Navigation anchors match real section IDs.
- [ ] Layout works on desktop and mobile.
- [ ] Keyboard focus remains visible.
- [ ] Reduced-motion preferences are respected.
- [ ] Browser console has no unexpected errors.
- [ ] README descriptions match the actual state of the projects.

## Deployment

The repository is a static website and can be hosted using GitHub Pages.

A typical setup is:

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under the build and deployment settings, choose **Deploy from a branch**.
4. Select the `main` branch and the repository root (`/`) as the publishing source.
5. Save the configuration.
6. Wait for the Pages deployment to complete, then use the published URL shown in the Pages settings.

The published site uses `index.html` as its entry point. Keep the CSS and JavaScript files at the paths referenced by the HTML unless you update those references.

For deployment troubleshooting, check the repository's Actions tab and the Pages status shown in repository settings.

## Development roadmap

The following are potential improvements, not claims about features already implemented:

- Add a dedicated project detail page or case-study format for major projects.
- Include clear links to source code, live demos, datasets, and technical write-ups.
- Document project methodology, assumptions, validation, and limitations.
- Add screenshots or carefully selected visuals where they improve understanding.
- Add automated checks for broken links and basic HTML quality.
- Review accessibility, keyboard navigation, contrast, and mobile usability as the site evolves.
- Keep project status labels accurate: completed, in progress, research, or concept.

## Contact

For opportunities and technical collaboration:

- **Email:** [padjipp@outlook.com](mailto:padjipp@outlook.com)
- **LinkedIn:** [linkedin.com/in/padjipp237](https://linkedin.com/in/padjipp237)
- **GitHub:** [github.com/padjipp237](https://github.com/padjipp237)

---

*P.P. — Data · Systems · Intelligence*
