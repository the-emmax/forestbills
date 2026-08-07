## 🌿 forestbills v2.1 — Tier 2 Feature Complete

### What's new

**Any bank, not just Chase**
The CSV parser now auto-detects column format and works with Chase, Bank of America, Wells Fargo, Capital One, and most other standard bank exports.

**Pattern learning for transfer attribution**
Instead of hardcoded account numbers, forestbills now learns who each transfer belongs to. The first time it sees an unrecognized transfer it asks — "Who is this from?" — with Always and Just this once options. Saved patterns are remembered across page reloads and future CSV uploads.

**Setup onboarding**
A guided 3-step first-run flow: enter names → download instructions for your bank → upload CSV. No more cold start.

**Configurable names (no account numbers required)**
Setup now only asks for your name and your partner's name. Transfer attribution is handled entirely through learned patterns.

**Settings panel**
Gear icon in the top right to update names and review or remove saved transfer patterns at any time.

**PDF export**
Every month has an Export PDF button. Generates a clean multi-page summary with total spend, each person's share, transfers made, balance owed, spend by merchant, and full transaction list.

**Per-month split percentage**
Each month has its own split percentage, independent of all other months. Click either percentage to edit it in-place — type a number, press Enter. The other person's percentage updates automatically. Custom months show a badge.

**Toast notifications**
Contextual feedback for every action — pattern saved, transfer assigned, month reassigned, settings saved, CSV loaded, pattern removed — all with undo where it matters (pattern removal, clear all data).

**Inline month reassignment**
Clicking "reassign month" on any transfer opens a picker directly in the transaction row. No modal, no navigation. Confirm and a toast with a "View" link jumps you to that month.

**Persistent localStorage**
All settings, splits, reassignments, and learned patterns survive page reloads and new CSV uploads. Clear all data has a 6-second undo window.

---

### Files
- `forestbills.html` — single-file app, open in any browser, no install required

### Upgrading from v1.0
Open the new file — your browser's localStorage will restore saved splits and reassignments automatically if you were using the same browser.
