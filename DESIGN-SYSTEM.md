# Design System

This document records the visual conventions currently present in the prototype. It is descriptive, not a claim of compliance with an official Telkomsel design system.

## 1. Visual direction
A light interface with white panels, a pale neutral page background, and red as the primary accent. The layout uses a top bar, desktop sidebar, content area, cards, and responsive breakpoints.

## 2. Design tokens
| Token | Current value | Usage |
|---|---|---|
| Primary red | `#e31b3d` | Primary actions and emphasis |
| Dark red | `#bd1230` | Hover and darker emphasis |
| Main text | `#202431` | Main content |
| Muted text | `#747b8a` | Secondary content |
| Border | `#e8eaf0` | Panel and control borders |
| Page background | `#f5f6fa` | Overall page |
| Blue accent | `#2563eb` | Declared CSS token; limited current usage |
| Font | Inter, sans-serif | Main typography |

## 3. Typography
- Font family: Inter with Arial/sans-serif fallback.
- Headings use heavier weights and tighter letter spacing.
- Body copy uses compact sizing suitable for dashboard-style UI.
- Eyebrow labels use uppercase text, bold weight, and letter spacing.

## 4. Components
- **Top bar:** Brand mark and top actions.
- **Sidebar navigation:** Navigation items with active and hover states.
- **Stepper:** Five-step purchase progress indicator.
- **Package card:** White card with border, quota, price, and selection affordance.
- **Panel:** White surface with subtle border and rounded corners.
- **Primary button:** Red filled action.
- **Input:** Light input surface with border and disabled state.
- **Saved-data banner:** Green-tinted confirmation banner.
- **Payment method:** Radio row with selected treatment.
- **Warning:** Red-tinted payment warning.
- **Success state:** Green success icon and receipt panel.
- **History item:** Transaction summary row.

## 5. Layout and responsiveness
- Desktop uses a two-column shell with a 238px sidebar.
- At widths below 900px, the shell becomes a single column and the sidebar is hidden.
- At widths below 600px, package cards and quick-action cards stack into one column and spacing is reduced.
- CSS breakpoints and behavior are defined in `css/style.css`.

## 6. Interaction states
Use the existing CSS states: active navigation, hover cards/buttons, selected payment method, disabled payment action, and active/done stepper states. New states should follow the same visual language.
