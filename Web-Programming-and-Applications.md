# 🌐 Course 2: Web Programming and Applications

## Overview
Focuses on both client-side and server-side development of web applications.  
Covers **HTML**, **CSS**, **JavaScript**, web frameworks, and backend technologies like **PHP** or **Node.js**.  
Students learn to design, build, and deploy interactive web apps.

## Prerequisites
- Basic programming knowledge  
- Familiarity with command-line tools  
- Understanding of the client-server model  

## Core Topics
- HTML5 and semantic web design  
- CSS3 and responsive layouts  
- JavaScript and DOM manipulation  
- Web servers, HTTP, and APIs  
- Backend programming (PHP, Node.js, or Python)  
- Database integration (MySQL, MongoDB)

## Recommended Resources
- *[HTML & CSS: Design and Build Websites – Jon Duckett](https://sites.math.duke.edu/courses/math_everywhere/assets/techRefs/HTML%20and%20CSS-%20Design%20and%20Build%20Websites_Jon%20Duckett_2011.pdf)*  
- [Front-End Developer Handbook](https://freecomputerbooks.com/Front-End-Developer-Handbook.html)  
- *Web Coding & Development All-in-One For Dummies*

## Common Challenges & How to Handle Them

| Challenge | Strategy |
|---|---|
| Inconsistent layouts across browsers | Use browser dev tools and frameworks like **Bootstrap** |
| Confusing CSS specificity | Use CSS debugging tools (e.g., **Stylelint**) |
| Overwhelmed by JavaScript frameworks | Master **vanilla JS** first before moving to **React/Vue** |
| Server configuration issues | Learn local environments (**XAMPP**, **Node local server**) |


---

## How to Use This File
- Skim the Overview and Core Topics to see the scope.
- Follow the Weekly Roadmap for a guided 6–8 week plan.
- Do at least one Lab each week and pick a Mini‑Project by Week 3.
- Use Tools/Setup to get your environment ready quickly.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Core Topics](#core-topics)
- [Recommended Resources](#recommended-resources)
- [Common Challenges & How to Handle Them](#common-challenges--how-to-handle-them)
- [Learning Outcomes](#learning-outcomes)
- [Weekly Roadmap](#weekly-roadmap)
- [Starter Stack & Setup](#starter-stack--setup)
- [Labs and Exercises](#labs-and-exercises)
- [Mini Projects](#mini-projects)
- [Deployment Tips](#deployment-tips)
- [FAQ](#faq)
- [Glossary](#glossary)
- [Contributing](#contributing)

## Learning Outcomes
You will be able to:
- Build accessible, responsive web pages with semantic HTML and modern CSS.
- Manipulate the DOM and handle events with vanilla JavaScript.
- Consume REST APIs and handle JSON, errors, and async flows.
- Build a simple backend (Node/Express or PHP) with CRUD endpoints.
- Deploy a front‑end and a basic API to a free hosting provider.

## Weekly Roadmap
- Week 1: HTML semantics, forms, accessibility basics.
- Week 2: Modern CSS, Flexbox/Grid, responsive patterns, design tokens.
- Week 3: JavaScript fundamentals, DOM, events, fetch API.
- Week 4: Client‑side routing basics; state and components (vanilla patterns).
- Week 5: Backend intro (Node + Express or PHP), REST, JSON, middleware.
- Week 6: Databases (SQLite/MySQL/MongoDB), CRUD, validation.
- Week 7: Authentication basics, sessions/JWT, security hygiene (OWASP Top 10 survey).
- Week 8: Deploy, environment variables, logging, monitoring.

## Starter Stack & Setup
- Install Node.js LTS, Git, and a code editor (VS Code) with extensions: ESLint, Prettier, Live Server.
- Initialize project:

```bash
# Frontend skeleton
mkdir web-course && cd web-course
npm init -y
npm install --save-dev eslint prettier lite-server
npx eslint --init
```

- Basic project structure:

```
web-course/
  public/
    index.html
    styles.css
    app.js
  package.json
  .eslintrc.cjs
  .prettierrc
```

## Labs and Exercises
- Lab 1: Build a responsive landing page with a nav, hero, and grid gallery.
- Lab 2: Form with validation (HTML5 + JS); show inline error messages.
- Lab 3: Fetch data from a public API (e.g., PokéAPI) and render a list with search.
- Lab 4: Build a small REST API with Express (GET/POST/PUT/DELETE for a resource).
- Exercise set: CSS specificity quizzes; JS array methods drills; HTTP status codes flashcards.

## Mini Projects
- Personal portfolio site with projects and contact form (email via Formspree/Netlify Forms).
- Blog engine: Markdown posts rendered on the client or server.
- Todo app with persistence (LocalStorage or REST backend).

## Deployment Tips
- Static sites: Netlify, GitHub Pages, Vercel.
- Node APIs: Render, Railway, or Vercel serverless functions.
- Keep secrets out of the repo; use environment variables (`.env`).

## FAQ
- Q: Should I learn a framework now?
  A: Master vanilla JS first; it makes learning React/Vue/Svelte far easier.
- Q: CSS feels inconsistent across browsers. What can I do?
  A: Use a reset/normalize, test early in multiple browsers, and leverage Flexbox/Grid.

## Glossary
- DOM: Document Object Model, a tree representation of your HTML.
- SPA: Single‑Page Application.
- REST: Representational State Transfer, a style for designing web APIs.
- CORS: Cross‑Origin Resource Sharing, browser rules for cross‑site requests.

## Contributing
PRs welcome: fix errors, add lab ideas, or new resource links. Ensure code blocks and tables render on GitHub.

> Last updated: 2025-11-12
