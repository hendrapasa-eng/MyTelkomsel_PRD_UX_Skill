# Interaction Specification

## 1. Navigation model
The JavaScript function `go(name)` switches the visible screen, updates the five-step purchase indicator, updates active navigation, and scrolls to the top.

Screen identifiers:
- `dashboard`
- `home` (package selection)
- `detail`
- `data`
- `payment`
- `success`
- `history`

## 2. Interaction inventory
| Element | User action | Current behavior |
|---|---|---|
| Dashboard “Beli Paket” | Click | Opens package selection |
| Quick navigation | Click | Opens its target screen |
| Package card | Click | Stores selected package in memory and opens detail |
| Continue from detail | Click | Opens user-data confirmation |
| “Ubah data” | Click | Enables/disables name and phone inputs |
| “Konfirmasi dan lanjutkan” | Click | Validates name and phone; opens payment when valid |
| Payment radio | Change | Updates selected styling and pulse-balance availability |
| “Bayar sekarang” | Click | Creates in-memory transaction and opens success when enabled |
| History navigation | Click | Opens transaction history |
| Back controls | Click | Return to the preceding purchase screen |

## 3. Validation
On user-data confirmation:
- Remove non-digit characters from the phone value for length validation.
- Reject a phone number with fewer than 10 digits.
- Reject a blank name after trimming whitespace.
- Show a browser alert when validation fails.
- Continue to payment when validation passes.

## 4. Payment availability
- Demo pulse balance is fixed at Rp25.000.
- If the selected method is pulse and the selected package price exceeds the balance, show a warning and disable “Bayar sekarang”.
- Otherwise, enable the button.
- E-wallet and bank transfer are labelled as simulations.

## 5. Transaction behavior
When payment is enabled and clicked:
1. Read selected package, phone number, price, method, and current localized date/time.
2. Add the record to the in-memory `transactions` array.
3. Render the history list.
4. Populate the success receipt.
5. Open the success screen.

The transaction array is not persisted. Reloading the page clears the history.

## 6. Implementation caveats
- The `save-data` checkbox is present and checked by default, but no JavaScript handler uses it.
- The displayed user data is hard-coded in `index.html`; it is not loaded from an account or storage.
- No actual payment request is made.
- Future changes must preserve the simulation disclaimer unless real services are implemented and verified.
