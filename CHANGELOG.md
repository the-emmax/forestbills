# Changelog

All notable changes to forestbills are documented here.

---

## [v2.2] — 2026-08-07

### Added
- Share image button — generates a retina PNG summary of the month and opens the native iOS/Mac share sheet. Includes both person cards, balance status, and top 10 merchants. Replaces the previous share URL approach.
- "Image ready!" success toast on generation completion
- "Generating image…" in-progress toast while html2canvas renders

### Changed
- Share button relabelled from "Share month" to "Share image" with camera icon
- Share mechanism changed from base64 URL encoding to image generation (html2canvas)

---

## [v2.1] — 2026-08-07

### Added
- Multi-bank CSV support — auto-detects column format for Chase, Bank of America, Wells Fargo, Capital One, and more
- Pattern learning system — app learns transfer attribution from user input and remembers patterns permanently via localStorage
- 3-step onboarding flow for first-time setup
- Settings gear panel — update names, review and remove saved patterns
- PDF export — per-month summary with spend breakdown, balances, and full transaction list (jsPDF, no server)
- Per-month split percentages — each month independent, click-to-edit in-place with live preview
- Toast notification system — green/blue/amber contextual feedback for all key actions
- Undo support via toast — pattern removal and clear all data both have timed undo windows (6s)
- Inline month reassignment picker — opens directly in transaction row, no modal
- "View" action on reassign toast — jumps to the target month
- CSV load success toast — transaction count and month range on every upload
- Settings saved toast confirmation
- localStorage persistence for splits, reassignments, patterns, and config
- Last loaded timestamp shown on upload screen

### Changed
- Split control replaced slider with click-to-edit percentage input — cleaner, more precise
- Transfer flagging now covers both persons (previously only flagged one)
- Setup no longer requires account numbers — pattern learning replaces hardcoded detection
- Merchant name cleaning improved — strips city/state suffixes, phone numbers, URLs, asterisk separators more aggressively
- Header subtitle updates dynamically to show both names once configured

### Fixed
- Column detection bug for Chase 7-column CSV format (Details / Posting Date / Description / Amount / Type / Balance / Check or Slip #)
- JS syntax error from multiline string in alert() that caused entire script to silently fail on load
- `wasConfirmed` undefined reference breaking renderApp after transfer confirmation
- Upload double-trigger bug from click event bubbling between upload zone and hidden file input
- `go()` function not exposed to window scope, causing inline onchange handlers to fail silently

---

## [v1.0] — 2026-08-06

### Added
- Chase CSV upload and parsing
- Month-by-month navigation with prev/next arrows
- Automatic merchant name extraction from raw Chase descriptions
- Transfer attribution by account number (last 4 digits) — Emma (...0328) and Mike (...7609)
- Transfer month assignment — flag prompt when transfer appears in wrong month, with this month / previous month / other month options
- Undo for transfer month reassignment
- Per-month split percentage slider (global)
- Split summary card — each person's share of spend, amount transferred, net still owed
- "Who owes what" status box — handles both owe, one owes, settled, overpaid states
- By merchant breakdown per month
- Full transaction list with color-coded badges
- localStorage persistence — splits and reassignments survive page reloads and new CSV uploads
- Save status indicator in header
- Settings panel with clear all data option
- PDF export (basic)
- "Change file" to reload without losing settings
- Configurable names — Emma and Mike replaced with setup-entered names
- Onboarding flow (3 steps)

---

## Roadmap

### Tier 3 (planned)
- Multi-account support — upload multiple CSVs (checking + credit card), merged unified view
- Data visualizations — monthly trend chart, spend by merchant donut chart
- Progressive Web App (PWA) — installable on iOS/Android, works offline
- Product spec document for v3 — scaling forestbills beyond a single household
