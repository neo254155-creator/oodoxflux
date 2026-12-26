# Dharti QA fixes

1. **Farmer booking (`/f/[token]`)** — Reserve space for the voice controls so **Fill it in myself** stays in place and opens the manual form on the first tap, even during loading, without activating the microphone.
2. **Demo login (`/login` → `/owner`)** — One tap on **Owner** should show immediate loading feedback and open the dashboard, with a clear retry option if sign-in fails.

## 3. Invoice payment choice (`/office/khata/112` → `/bill/23`)

### Original observation

Demo invoice `DAR/2026-27/000023` totals ₹17,200. The farmer has paid ₹8,600, leaving ₹8,600 on this bill. Selecting **Print or save as PDF** shows both balances, but the QR code requests ₹12,900 for all outstanding bills.

### Why this matters

A farmer opening a specific invoice may expect the QR code to settle only that bill. Scanning it would request ₹4,300 more than the farmer intended to pay.

### Provide two buttons

- **Pay this bill — ₹8,600**
- **Clear all dues — ₹12,900**

Use the current balances for the button amounts. Generate the QR code and UPI link for the selected option, and show the same amount beside the QR code. If both balances are equal, show only one payment option.
