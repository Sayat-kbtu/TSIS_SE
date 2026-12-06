# Sayat — Personal Portfolio Website

A personal portfolio website for Sayat, a Software Engineering student at KBTU (Kazakh-British Technical University, SITE program). The site is available in Kazakh, Russian and English, and works on desktop and mobile.

Built for the Software Engineering course, TSIS #01 (Vibe-Coded Personal Website).

- **Live site:** [https://YOUR-SUBDOMAIN.freedev.app]
- **Platform used for first version:** Bolt.new
- **Hosting:** InfinityFree (free hosting and subdomain)

## Features

- Home page with short introduction
- About, education (KBTU, SITE, previous school Daryn), skills, projects, hobbies, goals
- Language switcher: Kazakh (KZ), Russian (RU), English (EN)
- Responsive dark design for desktop and mobile
- Safe contact method and short privacy statement
- No private data published (no phone, address, grades or documents)

## Tech stack

- [React + Vite + TypeScript — confirm in package.json]
- [Tailwind CSS — confirm]
- Icons: [library name, licence]
- Static site, no back-end and no database

## Project structure

```
src/
  components/      page sections (Header, Hero, About, Education, Skills, Projects, ...)
  i18n/            translations: kz, ru, en
  App.tsx
public/
README.md
AGENTS.md
```

*Adjust to the real folder structure.*

## Getting started

Requirements: Node.js [version] and npm.

```bash
npm install
npm run dev      # start local dev server
npm run build    # create production build in dist/
npm run preview  # preview the build locally
```

## Deployment

1. Run `npm run build`.
2. Upload the contents of the `dist/` folder to the `htdocs/` folder on InfinityFree (File Manager or FTP).
3. Open the HTTPS version of the subdomain and check all three languages.

## Languages

All text lives in the translation files in `src/i18n/`. To add or change text, edit all three files (kz, ru, en) so that no string is left untranslated. The page language attribute and title change with the selected language.

## Acceptance criteria and testing

Requirements, user stories (US-01 to US-08), acceptance criteria (AC-01 to AC-08), tests and results are documented in the project report (`01_Report.pdf`).

## AI usage

The first version was generated with Bolt.new from a written requirements prompt. The code was then reviewed and edited by the author, with Claude used for planning and review. Details are in `03_AI_Evidence.pdf`.

## Privacy

The site publishes only the name, university, major, previous school, skills, interests and a chosen contact method. Private identifiers, address, phone number, grades and documents are not published.

## Licence and credits

- Source code: [choose a licence, e.g. MIT, or "All rights reserved"]
- Third-party libraries: React, Vite, Tailwind CSS [and others] under their own licences (see `package.json`)
- Icons and fonts: [names and licences]

## Author

Sayat, KBTU, SITE
Contact: [university email or LinkedIn link]
