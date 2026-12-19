# AGENTS.md — Project Working Instructions

## Project context
This repository contains an educational MyTelkomsel package-purchase UX prototype. It is a static front-end project using HTML, CSS, and vanilla JavaScript.

## Source of truth
- `index.html` defines page structure and example content.
- `css/style.css` defines styling and responsive layout.
- `js/app.js` defines screen navigation and prototype interactions.
- `PRD.md`, `UX-SPEC.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, and `ACCEPTANCE-CRITERIA.md` document intended and currently implemented behavior.

## Rules for changes
1. Keep the project framework-free unless the project owner explicitly requests a migration.
2. Do not add a backend, API, database, authentication, or payment integration without explicit approval.
3. Never claim that sample user details are retrieved from a real account.
4. Never claim that payment is real; preserve simulation labels and disclaimers.
5. Keep documentation aligned with actual code. If behavior changes, update the relevant specification and acceptance criteria.
6. Do not claim the save-data checkbox persists information unless persistence is implemented and tested.
7. Preserve responsive behavior at the existing 900px and 600px breakpoints unless a deliberate redesign is requested.
8. Avoid unnecessary dependencies and build tooling.
9. Use semantic HTML and native controls where practical.
10. Validate changes manually in a browser at desktop and mobile viewport widths.

## Before completing a change
- Check the affected flow from dashboard to history.
- Verify validation and payment availability behavior.
- Check browser console for errors.
- Update `CHANGELOG.md` with user-visible changes when the project owner maintains the log.
