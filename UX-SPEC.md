# UX Specification

## 1. UX intent
Reduce perceived effort in the package-purchase journey by making example destination details visible before payment. Users should be able to inspect the details, make corrections, and understand the next step.

## 2. UX principles
1. **Visibility:** Show package details, destination details, total cost, and payment status before the user commits to the simulated action.
2. **User control:** Provide back navigation and an explicit edit control for displayed user details.
3. **Error prevention:** Validate the name and phone number before proceeding.
4. **Clear feedback:** Explain why pulse payment is unavailable when the demo balance is insufficient.
5. **Honest system status:** Label payment methods and purchase completion as simulations.
6. **Consistency:** Reuse the same visual language, buttons, panels, and navigation patterns across screens.

## 3. Primary journey
| Stage | User goal | Interface response |
|---|---|---|
| Dashboard | Understand available actions and demo balance | Dashboard, quick actions, and Beli Paket CTA |
| Package selection | Find a suitable package | Three package cards with quota, price, and validity |
| Package detail | Check package information | Selected package details and continue action |
| User-data confirmation | Verify destination details | Example name and phone number, edit control, and validation |
| Payment | Check order and choose method | Order summary, payment methods, balance warning if applicable |
| Success | Understand outcome | Explicit simulated-success message and receipt |
| History | Review completed demo action | Session-only list of successful simulated transactions |

## 4. Screen-level UX guidance
### Dashboard
- Establish the page as the starting point.
- Display the fixed demo pulse balance as contextual information.
- Make package purchase and history discoverable.

### Package selection
- Present package options as separate clickable cards.
- Show the package name, quota, validity, and price in a scannable hierarchy.

### Package detail
- Reinforce the selected package.
- Make the price and validity easy to find.
- Provide a clear continuation action and a back action.

### User-data confirmation
- Explain why the data is shown.
- Distinguish the review state from the edit state.
- Keep the phone and name labels associated with their inputs.
- Give actionable validation feedback.
- Do not imply durable storage: the current implementation uses hard-coded example values and does not persist edits.

### Payment
- Repeat key order details to support verification.
- Clearly identify simulated e-wallet and bank-transfer options.
- Explain insufficient pulse balance next to the disabled action.

### Success and history
- Use explicit “simulasi” wording.
- Present package, phone number, amount, and status in a receipt-like summary.
- Explain that history is limited to the current page session.

## 5. Content and language
- Use concise Indonesian interface copy.
- Prefer action labels that describe the next step, such as “Beli Paket”, “Konfirmasi dan lanjutkan”, and “Bayar sekarang”.
- Avoid wording that suggests a real payment has occurred.
- Use clear, non-technical validation messages.

## 6. Accessibility and usability considerations
- Preserve visible labels for form fields.
- Ensure controls remain identifiable on narrow screens.
- Maintain sufficient contrast between text and backgrounds.
- Do not rely on color alone to communicate an error or disabled state; pair it with explanatory text.
- Use native buttons, inputs, and radio controls where possible.
- Test keyboard navigation and focus visibility in a future accessibility pass; this has not been formally verified.

## 7. Known UX limitations
- The save-data checkbox does not currently control persistence.
- Example profile data is not connected to an account.
- The history list is not persistent across reloads.
- Accessibility conformance and usability outcomes have not been formally measured.
