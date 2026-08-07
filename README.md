# forestbills — Bill Split Dashboard
### A household finance tool built with AI-assisted development

**Live demo:** [forestbills.netlify.app](https://forestbills.netlify.app/) <br>
**Current version:** v2.2 <br>
**Built with:** HTML · CSS · JavaScript · PapaParse · jsPDF · Claude (Anthropic) <br>
**Role:** Product Manager / sole builder

---

## The problem

My husband and I share a joint checking account for household expenses. Every month we each transfer our share of the bills into the account — but tracking whether those transfers were accurate, which month they covered, and who still owed what required manual spreadsheet work that was easy to get wrong.

The specific pain points were:

- No built-in split calculation in bank CSV exports
- Transfers don't always land in the same month as the bills they cover
- Our split percentage occasionally changes month to month
- No clear view of the running balance between us at any given time

A spreadsheet could handle the math, but not the logic.

---

## What it does

A single-file web app that parses any bank's CSV export and turns it into a monthly bill-split dashboard. No server, no login, no installation — open the file in a browser and upload your data.

**Core features:**

- **Works with any bank** — Chase, Bank of America, Wells Fargo, Capital One, and more. Column format is auto-detected.
- **Pattern learning** — on first encounter of an unrecognized transfer, prompts "Who is this from?" with Always / Just this once options. Saved patterns are remembered forever.
- **Month-by-month navigation** — arrow through each month independently
- **Per-month split percentage** — click either percentage to edit in-place. Type a number, press Enter. The other person's updates automatically.
- **Transfer month assignment** — flags transfers that may belong to a different month, prompts for confirmation with undo
- **Inline month reassignment** — click "reassign month" in the transaction list to pick a new month without leaving the page
- **PDF export** — clean monthly summary with spend by merchant and full transaction list
- **Toast notifications** — contextual feedback with undo for pattern removal and clear all data
- **Persistent settings** — names, splits, patterns, and reassignments survive page reloads and new CSV uploads via localStorage

---

## How I built it

Built entirely using **Claude** (Anthropic) through an iterative conversation — no code editor, no framework, no build step.

I drove every product decision while Claude handled implementation. Key decisions:

**Why a local HTML file?** The data is sensitive financial information. Local-only means zero data leaves the device. The portability tradeoff (no automatic sync between users) is acceptable for a two-person household tool.

**Why pattern learning instead of account numbers?** Hardcoded account numbers only work for one bank. Pattern learning works for any bank, any transfer type (Zelle, Venmo, direct deposit), and gets smarter over time. It also removes a friction point from setup.

**Why flag transfers instead of auto-assigning months?** Rather than inferring the correct month algorithmically (fragile), the app surfaces ambiguity to the user and remembers the decision. Asked once, never again.

**Why per-month splits instead of global?** A global setting changes every month at once. Some months one person covers more. Per-month is more accurate and more honest about how households actually work.

---

## Version history

| Version | Date | Description |
|---------|------|-------------|
| v2.2 | Aug 7, 2026 | Share as image — native share sheet with PNG month summary |
| v2.1 | Aug 7, 2026 | Pattern learning, multi-bank support, PDF export, toasts, inline reassignment, click-to-edit splits |
| v1.0 | Aug 6, 2026 | Initial release — Chase CSV, month navigation, transfer flagging, per-month splits, localStorage |

See [CHANGELOG.md](CHANGELOG.md) for full details.

---

## What I'd build next (Tier 3)

1. **Multi-account support** — upload multiple CSVs (checking + credit card) and merge into a unified view
2. **Data visualizations** — monthly trend chart, spend by merchant donut, running balance line
3. **Progressive Web App** — installable on iOS/Android, works offline with home screen icon
4. **Product spec for v3** — scaling forestbills beyond a single household

---

## Reflections on AI-assisted development as a PM

Using Claude to build this changed how I think about the PM–engineering relationship. When I had to specify behavior precisely enough for an AI to implement it, I found gaps in my own thinking faster than I would have in a normal spec review. Vague requirements produce vague output immediately.

The skills that made this project go well were entirely product skills: problem definition, scope judgment, iteration, and clear communication of desired behavior. The implementation was handled by the AI. That's an increasingly accurate description of how software gets built — and PMs who understand how to work in that model will have a significant advantage.

---

*Built June–August 2026.*
