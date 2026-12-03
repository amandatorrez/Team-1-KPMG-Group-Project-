# Lab 8: AI Drafting Assistant and Governance

**Completed:** November 3, 2026
**Role in final project:** The AI opportunity and the controls that make it safe (sections B4 and B5).

| File | What it is |
|---|---|
| `Lab08_Report_Black.docx` | Strategy analysis, system design, Claude Project setup, tests, organizational impact |
| `figures/fig01` | System design: inputs, processing, outputs, controls, publishing, feedback |
| `figures/fig02–05` | Project setup, knowledge files, instructions and accuracy rules |
| `figures/fig06–11` | Test outputs 1–4 (Test 3 broke an accuracy rule) |
| `figures/fig12–13` | Test 3 retest after the instructions were fixed |

## Governance controls shown
- A human approves every output. Drafts are never presented as final.
- Answers come only from approved knowledge files. No invented facts. Missing details are marked `[VERIFY]`.
- Sensitive and crisis topics go to staff.
- Confidential data is not allowed in the tool.
- Test failures lead to rule changes and a retest. Error rates are tracked before the tool is expanded.

## Applying it to WOC
A support reply assistant built on the WOC FAQ and a written late-fee policy. It drafts replies for Email and Instagram DM tickets, and staff approve each one before it is sent. This targets the 24-hour channels while keeping late-fee decisions consistent.

*Example organization in the lab: Utah Jazz. Public information only.*
