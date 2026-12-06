# AGENTS.md

Instructions for AI coding assistants working on this repository.

## Project

Sayat — Personal Portfolio Website (TSIS #01, Software Engineering, KBTU).
A static, responsive personal website in Kazakh, Russian and English.

## Scope

In scope: home, about, education, skills, projects, hobbies, goals, contact and privacy statement, language switcher.
Out of scope: login or user accounts, payments, databases, back-end, storing any visitor data.

## Commands

```bash
npm install       # install dependencies
npm run dev       # local dev server
npm run build     # production build into dist/
npm run preview   # preview the build
npm run lint      # if configured
```

## Conventions

- Stack: [React + Vite + TypeScript + Tailwind CSS — confirm in package.json]
- Components live in `src/components/`, one file per page section.
- All visible text lives in the translation files (`src/i18n/` kz, ru, en). Never hard-code text in components.
- Every new string must be added to all three languages in the same change.
- Use semantic HTML, alt text for images, visible focus styles, sufficient colour contrast.
- Keep the code small and readable. Do not add a package without a clear reason.
- Commit messages: short and meaningful, e.g. `Add Kazakh translation for skills section`.

## Privacy and safety rules

- Never publish a phone number, home address, ID numbers, grades, documents or photos of other people.
- No secrets, tokens or passwords in code, config or commits.
- Do not invent projects, achievements, skills or experience. Use only facts provided by the author.
- No placeholder text such as "Project One" in the released site.

## Acceptance criteria

- AC-01: the home page shows the name and introduction.
- AC-02: the education section shows KBTU, SITE and Daryn.
- AC-03: the skills section shows C++, Python, JavaScript, HTML, CSS and Git.
- AC-04: KZ, RU and EN switch all content, labels and the page title.
- AC-05: no horizontal scrolling on a 375 px wide screen.
- AC-06: a safe contact method is visible, with no phone or address.
- AC-07: every project card is a real project.
- AC-08: a privacy statement is visible in the contact section.

Full requirements, tests and results are in `01_Report.pdf`.

## Definition of done

The site opens over HTTPS, has no broken links or missing assets, is complete in three languages, passes the planned tests on desktop and mobile, and the author can explain the code and the AI-assisted decisions.
