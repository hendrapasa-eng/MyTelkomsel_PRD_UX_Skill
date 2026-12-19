# MyTelkomsel Prototype — PRD + UX Skill

Dokumentasi Product Requirements Document (PRD) dan UX Skill untuk prototype pembelian paket internet MyTelkomsel pada Worksheet 12.

## Tujuan
Prototype ini mengeksplorasi solusi untuk mengurangi pengisian data berulang ketika pengguna membeli paket internet. Data nama dan nomor telepon contoh ditampilkan kembali agar pengguna dapat memeriksa atau mengubahnya sebelum pembayaran.

## Isi repository
- `PRD.md` — product brief, problem statement, goals, scope, user flow, requirements, dan constraints.
- `UX-SPEC.md` — UX principles, user journey, usability considerations, and content guidance.
- `DESIGN-SYSTEM.md` — visual tokens and component rules reflected in the current UI.
- `INTERACTION-SPEC.md` — screen transitions, controls, validation, and simulated payment behavior.
- `ACCEPTANCE-CRITERIA.md` — testable acceptance criteria for the current prototype.
- `AGENTS.md` — working instructions for AI coding agents and contributors.
- `COMPARISON.md` — distinction between PRD Only and PRD + UX Skill.
- `CHANGELOG.md` — change history (to be maintained by the project owner).
- `index.html`, `css/style.css`, `js/app.js` — prototype source code.

## Run locally
1. Extract or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` with Live Server, or open it directly in a browser.
4. Start from the dashboard and select **Beli Paket**.

No build step or package installation is required.

## Prototype screens
Dashboard, package selection, package detail, user-data confirmation, payment, success, and transaction history.

## Technical notes and limitations
- Built with HTML, CSS, and vanilla JavaScript.
- No backend, API, authentication, database, or real payment gateway.
- User data is example data embedded in the HTML.
- Transaction history is held in a JavaScript array and lasts only for the current page session; it is not persistent storage.
- The “Simpan data ini untuk pembelian berikutnya” checkbox is present in the UI, but the current JavaScript does not implement persistence or checkbox-dependent behavior.
- Payment success is simulated. E-wallet and bank transfer are labels for simulated methods, not real integrations.
- Pulse balance is a fixed demo value of Rp25.000. Pulse payment is disabled when the balance is lower than the selected package price.

## Links
- Live prototype: [Add deployed URL]
- PRD Only repository: [Add repository URL]
- PRD + UX Skill repository: [Add repository URL]

## Disclaimer
This is an educational prototype and is not an official MyTelkomsel product or a real transaction service.
