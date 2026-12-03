<!-- Proposed team README by Spencer Black. If the team agrees, rename this file to README.md. -->

# Wasatch Outfitters Collective: Customer Support Modernization

**IS 3060 Information Systems, Fall 2026: Final Consulting Project**
**Project track:** Track B, Customer Support
**Team 1:** Amanda Torrez, Diana Tellez, Errol Dyer, Spencer Black

This repository holds the evidence behind our final recommendation to Wasatch Outfitters Collective (WOC). Each `milestone-0X` folder is one milestone lab, in the order it was completed. Inside each one, every team member's work sits in their own subfolder. Each artifact builds on the one before it: the data shows the problem, the prototypes show the fix, and the later labs supply the AI, governance and rollout pieces.

---

## The WOC problem

WOC's support team handled **800 tickets between January and June 2026**. The data from Lab 2 shows three problems:

| Finding | Evidence (from `woc_track_b_support.csv`) |
|---|---|
| **The busiest channels are the slowest.** | Email (316 tickets) averages **23.6 hrs** to resolve and Instagram DM (167) averages **24.6 hrs**. Phone (244) and Web Form (73) both average **2.1 hrs**. |
| **Most tickets are routine questions.** | Rental Availability (329), Class Registration (166) and Gear Recommendation (118) make up **77%** of volume. Customers could answer most of these themselves. |
| **Late-fee decisions are inconsistent.** | Late Fee Dispute is the only topic where waivers vary: **67 waived and 46 not waived**, with no visible policy behind the split. |

Average customer satisfaction is **3.0 / 5** across the 562 rated tickets.

**Problem statement:** WOC's slowest channels carry most of its support volume, and much of that volume is routine questions customers could answer themselves. The result is day-long waits, inconsistent late-fee decisions and middling satisfaction.

**Recommendation in one line:** Steer routine questions to a self-service FAQ and portal, route the rest through one structured intake channel, add an AI drafting assistant with a human approving every reply, and set a written late-fee policy. Roll it out as a controlled pilot.

---

## Repository map

| # | Folder | Lab | Artifact | Completed (Spencer) |
|---|---|---|---|---|
| 1 | [`milestone-01`](milestone-01/) | Lab 2 | Tableau dashboard, WOC ticket data, consulting memo | Sep 10, 2026 |
| 2 | [`milestone-02`](milestone-02/) | Lab 3 | WOC FAQ mobile app prototype (Thunkable) | Sep 17, 2026 |
| 3 | [`milestone-03`](milestone-03/) | Lab 7 | Three AI-generated website drafts: as-is → improved → innovative process | Oct 29, 2026 |
| 4 | [`milestone-04`](milestone-04/) | Lab 8 | AI drafting assistant with human approval, knowledge files, tests, governance controls | Nov 3, 2026 |
| 5 | [`milestone-05`](milestone-05/) | Lab 10 | AI business case, proof of concept, KPIs, pilot budget, risks and rollout plan | Nov 15, 2026 |
| 6 | [`milestone-06`](milestone-06/) | Final | Executive consulting presentation | Dec 2026 |

*"Completed" dates are when Spencer finished and submitted each lab. The labs were added to this repository afterward. Teammates can add their own dates.*

---

## Artifact descriptions

### 1. Lab 2: Tableau WOC Support Dashboard → *the problem, in data*
A Tableau dashboard built from WOC's ticket data. It shows ticket volume and resolution time by channel, the topic mix, and fee waivers by topic. The memo concludes that the slowdown comes from overloaded high-volume channels, not from the support system as a whole, and that the waiver inconsistency is limited to late-fee disputes.
Amanda's published Tableau Public dashboard is linked in `milestone-01/README.md`.
**Feeds presentation section:** B1 Problem framing, B2 Data and dashboard evidence.

### 2. Lab 3: WOC FAQ App (Thunkable) → *the self-service fix*
A mobile prototype with four topic buttons: Rental Questions, Class Info, Late Fees and Contact Us. A "Still need help" button leads to a human. A customer can settle a routine question in two taps without opening a ticket. This is the deflection idea at the center of the Track B recommendation.
**Feeds:** B3 Process and solution design, B6 Prototype demonstration.

### 3. Lab 7: Vibe-coded process prototype → *redesigning intake*
Three HTML/Bootstrap drafts built with ChatGPT for an inquiry-intake process. The drafts move from scattered email and phone inquiries (Draft 1), to one validated form plus a searchable list (Draft 2), to a status tracker and a staff pipeline dashboard (Draft 3). The prompts are saved as evidence. The same pattern applies to WOC: replace slow email and DM threads with one structured form, let customers check their own status, and show staff where tickets are stuck.
**Feeds:** B3 Process design, B6 Vibe-coded prototype demonstration.

### 4. Lab 8: AI assistant and governance → *the AI opportunity and its controls*
A Claude Project that drafts content from structured inputs and approved knowledge files. Every output goes to a person for review. Its rules ban invented facts, mark missing details with `[VERIFY]`, and send sensitive topics to staff. Four documented tests, including one failure that was fixed and retested, show how the controls work. For WOC, the same design becomes a support reply assistant built on the FAQ and late-fee policy, with a human approving every reply.
**Feeds:** B4 AI, CRM or automation opportunity, B5 Cybersecurity, privacy and governance.

### 5. Lab 10: AI proposal and implementation plan → *making it realistic*
A full AI business case. It covers the opportunity analysis, a Teachable Machine proof of concept, KPI targets, a 16-week pilot budget (about $118.7K), an outsourcing analysis, implementation risks with mitigations, and a go/no-go gate before full rollout. The same pilot-first structure, KPIs and risk approach shape the WOC rollout plan.
**Feeds:** B5 Governance and risk, B7 Implementation roadmap.

### 6. Final presentation
The executive deck and speaker notes go here.

---

## How to view the artifacts

- **Tableau workbooks (`.twb`):** open in Tableau Desktop or Tableau Public. The WOC workbook uses `milestone-01/Spencer-Black/data/woc_track_b_support.csv`.
- **Website prototype:** download the `milestone-03/Spencer-Black/prototype/` folder and open any `index_v*.html` in a browser. No server is needed.
- **Thunkable app:** links are in `milestone-02/Spencer-Black/README.md`.
- **Reports (`.docx`):** download and open in Word. Key screenshots are also saved as images in each folder, so they can be viewed on GitHub directly.
