# forestbills
# Bill Split Dashboard
### A household finance tool built with AI-assisted development

[**Live demo:** `[https://forestbills.netlify.app/]`  ](https://forestbills.netlify.app/) <br>
**Built with:** HTML · CSS · JavaScript · PapaParse · Claude (Anthropic)  
**Timeline:** Iterative, over a single session  
**Role:** Product Manager / sole builder

---

## The problem

My husband and I share a joint Chase checking account for household expenses. Every month we each transfer our share of the bills into the account — but tracking whether those transfers were accurate, which month they actually covered, and who still owed what required manual spreadsheet work that was easy to get wrong.

The specific pain points were:

- Chase's exported CSV has no built-in split calculation
- Transfers don't always land in the same month as the bills they cover, making month-by-month reconciliation misleading
- Our split percentage occasionally changes (e.g. one of us covers more during a month with unusual expenses)
- Neither of us had a clear, at-a-glance view of the running balance between us

A spreadsheet could handle the math, but not the logic — there was no clean way to flag a late transfer and say "this belongs to last month."

---

## What I built

A single-file web application that parses a Chase CSV export and turns it into a monthly bill-split dashboard. No server, no login, no installation — just open the file in a browser and upload your data.

**Core features:**

- **Month-by-month navigation** — arrow through each month independently
- **Automatic merchant name extraction** — strips transaction noise (POS DEBIT, PPD ID, store numbers, locations) to surface clean names like "Google YouTube Tv", "Dominion Energy", "Pennymac"
- **Transfer attribution by account number** — transfers from account ...0328 credit Emma, transfers from ...7609 credit Mike, detected automatically from the description field
- **Transfer month assignment** — when a transfer appears in the wrong month, the dashboard flags it and prompts the user to confirm which month it covers, with one-tap options for this month, previous month, or a custom picker. Fully undoable
- **Per-month split percentage** — each month has its own adjustable slider, defaulting to 50/50. Custom months are badged so you can see at a glance which ones have been adjusted
- **Persistent settings** — split percentages and transfer reassignments are saved to localStorage and survive page reloads and new CSV uploads
- **Live balance calculation** — each person's card shows share of spend, amount transferred, and net still owed, with a clear summary box for the overall monthly status

---

## How I built it

This project was built entirely using **Claude**, Anthropic's AI assistant, through an iterative conversation — no code editor, no framework, no build step.

I approached it the way I approach any product: I started with the problem, not the solution. My first prompt wasn't "write me a dashboard" — it was a description of the workflow I was trying to replace and what information I needed to see. From there, I drove the product decisions while Claude handled implementation:

- I identified that merchant names were showing as "DEBIT" and directed the fix (parse the Description column, strip noise)
- I noticed the transfer attribution logic was wrong (Mike's transfer was crediting the wrong month) and defined the correct behavior
- I caught the UX issue where flagging buttons were unreadable on the amber background and specified the fix
- I decided to scope down from a multi-tab dashboard to a single focused monthly view after seeing what was actually useful
- I specified that Emma's transfers needed the same flagging treatment as Mike's — the first version only prompted for Mike
- I defined the localStorage persistence requirement and what "clear saved data" should look like

Each iteration was a product decision followed by implementation, reviewed, then refined. The git history of this conversation is effectively a product changelog.

---

## Key product decisions and reasoning

**Why a local HTML file instead of a web app?**
The data is sensitive financial information. A local file with no server means zero data leaves the device. For a household tool used by two people, this is the right call — the portability tradeoff (no automatic sync between users) is acceptable.

**Why flag transfers instead of auto-assigning them?**
An earlier version assigned all credits to the month they appeared in. This produced incorrect balances whenever a transfer was delayed. Rather than trying to infer the correct month algorithmically (fragile), I chose to surface the ambiguity to the user and let them resolve it explicitly. The system remembers the decision, so it only asks once per transfer.

**Why per-month split percentages instead of a global setting?**
A global slider changes every month at once, which doesn't reflect how households actually work. Some months one person covers more. The per-month model is more accurate and more honest — and the "custom" badge makes it easy to audit which months were non-standard.

**Why localStorage instead of a backend?**
For a two-person household tool, the complexity of authentication, a database, and sync logic isn't justified. localStorage gives persistence with zero infrastructure. The tradeoff — settings don't sync between devices — is documented and acceptable for this use case.

---

## What this demonstrates

**Product thinking:** I defined the problem before touching any tooling. Every feature exists because I identified a specific user need, not because it was technically interesting to build.

**Iteration discipline:** The tool went through 11 major versions in a single session. Each version was driven by a specific observation — something that didn't work, a use case that wasn't covered, a UI that was confusing. I shipped, reviewed, and refined.

**Technical literacy:** I don't write JavaScript professionally, but I can read it, reason about it, and direct an AI to write it correctly. I caught parsing bugs by looking at the output, not the code. I knew to ask about localStorage before assuming it would work in an artifact environment.

**Scope judgment:** I cut features. An early version had four tabs, a running-total view, and a monthly trend chart. I removed them when I realized they added complexity without answering the question I actually needed to answer each month: who owes what right now?

**User research:** I am the user. This is genuine dogfooding. The edge cases I found (late transfers, the Emma attribution gap, unreadable button text) were found by actually using the tool, not by imagining how someone might use it.

---

## What I'd build next

If I were taking this to a v2, the prioritized roadmap would be:

1. **Configurable names and account numbers** — remove the hardcoded "Emma" / "Mike" / account numbers so any household can use it without editing code
2. **Onboarding flow** — a first-run setup screen with step-by-step instructions for downloading the Chase CSV
3. **Monthly summary export** — PDF or CSV download of the month's breakdown, shareable without requiring the recipient to have the tool
4. **Multi-account support** — allow uploading multiple CSVs (checking + credit card) and merging them into a unified view
5. **Sync via shared Google Sheet** — export reassignments and splits to a shared spreadsheet so both users stay in sync without a backend

The limiting constraint on v1 was time, not imagination. All five of these are technically straightforward — the product decisions are already made.

---

## Reflections on AI-assisted development as a PM

Using Claude to build this changed how I think about the PM–engineering relationship. When I had to specify behavior precisely enough for an AI to implement it, I found gaps in my own thinking faster than I would have in a normal spec review. Vague requirements produce vague output immediately — there's no engineer to fill in the gaps through intuition or a Slack thread.

The skills that made this project go well were entirely product skills: problem definition, scope judgment, iteration, and clear communication of desired behavior. The implementation was handled by the AI. That's an increasingly accurate description of how software gets built — and PMs who understand how to work in that model will have a significant advantage.

---

*Built in June 2026. Source available on request.*
