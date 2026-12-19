# Acceptance Criteria

These criteria describe the current prototype behavior and can be used for manual verification.

## Dashboard and navigation
- [ ] On initial load, the dashboard is visible.
- [ ] The dashboard displays the example user greeting and demo pulse balance.
- [ ] Selecting “Beli Paket” opens package selection.
- [ ] The transaction-history navigation opens the history screen.

## Package selection and detail
- [ ] Three package cards are displayed.
- [ ] Selecting a package opens its detail screen.
- [ ] The detail screen reflects the selected package name, quota, validity, and price.
- [ ] The user can return to package selection.

## User-data confirmation
- [ ] The example phone number and name are displayed.
- [ ] The user can toggle the inputs between disabled and editable states using “Ubah data”.
- [ ] A blank name prevents continuation.
- [ ] A phone number containing fewer than 10 digits prevents continuation.
- [ ] Valid data allows the user to proceed to payment.
- [ ] The UI does not claim that edited data is persistently saved.

## Payment
- [ ] The payment screen displays the selected package, phone number, and total price.
- [ ] Pulse, e-wallet (simulation), and bank transfer (simulation) options are displayed.
- [ ] With the demo balance of Rp25.000, pulse payment is disabled for a package costing more than Rp25.000.
- [ ] An explanatory insufficient-balance warning is shown when pulse is unavailable.
- [ ] Selecting a simulated alternative method enables the pay button.

## Success and history
- [ ] Clicking an enabled pay button opens the success screen.
- [ ] The receipt reflects the selected package, phone number, and price.
- [ ] The success state clearly identifies the transaction as simulated.
- [ ] The transaction appears in history during the current page session.
- [ ] Reloading the page clears the in-memory transaction history.

## Responsive behavior
- [ ] At widths below 900px, the sidebar is hidden and the content uses a single-column shell.
- [ ] At widths below 600px, package cards stack into one column.
- [ ] No horizontal overflow is introduced in the tested viewport sizes.

## Known non-implemented behavior
- [ ] Do not treat the save-data checkbox as functional persistence; it is currently visual only.
- [ ] Do not expect real account, API, database, or payment gateway behavior.
