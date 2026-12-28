# AI TPM Practitioner Track — Batch 2 · Completed Workbooks and Capstones

**Learner:** Aravind Kattamuri· **Programme:** UST AI Technical Program Manager — Practitioner Track (Batch 2), Sessions 1–14
**Case:** Aranya General Insurance — ClearClaim (Part A) and Policy Servicing Phase 2 (Part B). Everything in the case is fictional training data.

This repo holds 14 completed session workbooks and 2 capstone submissions. Each lab follows the same order the instructor asked for: the prompt I ran, Claude's first answer, Claude's self-check, then my corrected answer and the reflection boxes.

---

## 1. What is in this repo

| # | File | Session / Day | Work product | What it contains |
|---|---|---|---|---|
| 1 | `Day01_S1_WP1_AI-TPM-Charter_Workbook.docx` | S1 · Day 1 | WP1 AI TPM Charter | Labs 1–3 (is it green, gate test, status line), Charter, auditor challenge, peer check |
| 2 | `Day02_S2_WP2_AIDLC-Delivery-Blueprint_Workbook.docx` | S2 · Day 2 | WP2 Delivery Blueprint | Gates by risk, ST-08 criteria and permissions, trace report, role matrix, harness, audit drill |
| 3 | `Day03_S3_WP3_People-Agent-Capacity-Plan_Workbook.docx` | S3 · Day 3 | WP3 Capacity Plan + RACI | Constraint maths (options A–E), backlog allocation, RACI, reply to Meera |
| 4 | `Day04_S4_WP4_Risk-Guardrails-Release-Decision_Workbook.docx` | S4 · Day 4 | WP4 Risk, Guardrails, Release Decision | AI risks, guardrails sheet, five-dimension go-live call, decision memo, escalation |
| 5 | `Day05_S5_WP5_Run-Governance-Pack_Workbook.docx` | S5 · Day 5 | WP5 Run Governance Pack | OpsAgent approval matrix, paging table, incident rules, run-cost and pricing |
| 6 | `Day06_S6_WP6_Solution-Narrative_Workbook.docx` | S6 · Day 6 | WP6 Solution Narrative | Discovery notes with quoted lines, 104-word narrative, CIO objection answer |
| 7 | `Day07_S7_WP7_Change-Adoption-Plan_Workbook.docx` | S7 · Day 7 | WP7 Change & Adoption Plan | Resistance playbook, override diagnosis, hand-off card, disclosure note, Vinod role-play, negotiation |
| 8 | `Day08_S8_WP8_Value-Estimate-Pricing_Workbook.docx` | S8 · Day 8 | WP8 Value, Estimate, Pricing | Outcomes vs baselines, three-scenario estimate, pricing models, CFO role-play, readout |
| 9 | `Day09_S9_WP9_Capstone-A-Defence_Workbook.docx` | S9 · Day 9 | **WP9 Capstone A defence** | One-page summary, 4 contradictions fixed, talk track, challenge cards, scenarios, mock panel, scores |
| 10 | `Capstone-A_Engagement-Playbook_WP1-WP9_Final.docx` | Capstone A | **Final playbook** | Decision first, one line per WP, the fixed WP1–WP8, evidence list. Bring this to the defence |
| 11 | `Day10_S10_WP11_AI-Delivery-Model-Guardrails_Workbook.docx` | S10 · Day 10 | WP11 Delivery Model | Stages and gates for Aranya, evolved roles, ordered approvals, security-lead role-play |
| 12 | `Day11_S11_WP12_Agent-Workflow-Map_Workbook.docx` | S11 · Day 11 | WP12 Agent Workflow Map | Hand-off contracts, CHG-2417 trace, checkpoints, overnight log, ownership cards |
| 13 | `Day12_S12_WP13_Quality-Acceptance-Plan_Workbook.docx` | S12 · Day 12 | WP13 Quality Plan | 30 right answers, 40-case test set, pass marks, vendor re-score, after-go-live rules |
| 14 | `Day13_S13_WP14_Recovery-Plan_Workbook.docx` | S13 · Day 13 | WP14 Recovery Plan | Real status vs 45 greens, root cause, CR-05 test, options, steering note, RAID owners |
| 15 | `Day14_S14_WP15_Capstone-B-Phase2-Proposal_Workbook.docx` | S14 · Day 14 | **WP15 capstone workbook** | Six parts, contradiction hunt, value case, executive summary, pitch, rehearsal, defence notes |
| 16 | `Capstone-B_Phase2-Proposal_WP15_Executive-Committee_Final.docx` | Capstone B | **Final proposal** | Executive summary plus the six parts, the standalone submission |
| 17 | `README.md` | — | — | This file |

**Capstone submissions (3 files):** Capstone A = files 9 and 10. Capstone B = files 15 and 16. The WP12, WP13 and WP14 pages that Capstone B also asks for are files 12–14.

---

## 2. How to upload (5 minutes)

1. Open `C:\Users\309376\Downloads\output files`. All 17 files are there.
2. **Before committing, read the boxes marked "DONE BY: YOU"** (see section 4) and change any wording you would not say yourself. The panel will ask you about these.
3. In your GitHub repo, click **Add file → Upload files**, drag in all 17 files, and commit with the message `Completed AI TPM Batch 2 workbooks S1–S14 and capstones A and B`.
   With git instead:
   ```bash
   git add *.docx README.md
   git commit -m "Completed AI TPM Batch 2 workbooks S1-S14 and capstones A and B"
   git push
   ```
4. Submit to the facilitator:
   - Capstone A: files 9 and 10.
   - Capstone B: files 15 and 16, plus 12–14. The rehearsal transcript and Claude's three actions are inside file 15.
5. Add your panel-window slot to file 9 ("My defence slot") once the schedule is published.

---

## 3. Assumptions I made (say these out loud if asked)

| Area | Assumption | Why |
|---|---|---|
| Own data | Where a workbook asked for "your own client / team / engagement" notes, I used the fallback the workbook allows: Vikram's voice note, retro section F, value-case section D, or the Aranya case. S11 and S12 use cleaned, generic examples from service-desk / status-report work. | No real client data may go into a tool |
| Capstone A | Built on my own WP1–WP8, not the sample portfolio file. My own artefacts had 4 real contradictions, all found and fixed (file 10, section 3). | The defence scores my thread |
| Capstone B | Built on my own WP12–WP14 (40-case test set; nominee and sum-insured pass mark 100%). The model summary file (60 cases at 98%) was used only to cross-check. | Consistency across my own work products |
| Phase 2 cost | ₹55 lakh = ₹37.26L spent to week 9 + ₹9L vendor fees for weeks 10–12 + about ₹2L reduced vendor support for weeks 13–16 + about ₹6.3L run cost. | The post-week-12 vendor fee is not in the data. To confirm with Sanjay |
| QA hours | UST tester 4 h a week, plus Leena's QA budget raised to 5 h a week until week 13, gives the 9 h needed. | The data shows a 2 h gap otherwise |
| Dates | Week 9 ends 5 Mar 2027. Re-test 2 Apr. Build ends 23 Apr. Earliest sign-off Mon 3 May 2027. | Follows from WP13's four-clean-weeks rule |

---

## 4. "DONE BY: YOU" boxes — read and personalise before committing

These are written in my voice, based on the case. Review each one:

- **Every session:** "My commitment… on Monday".
- **S1:** peer-check keep/improve lines.
- **S2:** peer check.
- **S3–S5:** "Would Meera agree / decide?"
- **S6:** own client notes (Part B).
- **S7:** own team comments (Part B).
- **S8:** own engagement data (Part B).
- **S9:** evidence list, three actions with dates (29–30 Dec 2026), defence slot, least-ready question.
- **S10:** "step I expect to struggle with" and the WP11 summary.
- **S11:** one-line hand-off example (Before Lab 1) and Step 4, my own work.
- **S12:** Before Lab 1, the access-request triage example in Step 4, and the WP13 summary.
- **S13:** Before Lab 1 and Step 4, plus the WP14 summary.
- **S14:** what I will change, the WP15 summary, what I'll steal, the defence answers, and then vs now.

---

## 5. Panel crib sheet — the answers I must be able to give without notes

### Capstone A (ClearClaim) — 40 min: 15 present · 10 challenge · 10 unseen scenario · 5 then vs now

**My decision (first 2 minutes).** I paused IntakeAssist's full Friday go-live and escalated the date to Meera.
- **Evidence:** unusual formats 71% and multi-condition claims 80% against a 90% bar (overall 82% on 97 claims). The runbook was untested and no one was on call.
- **Four conditions for a limited release:** Neha, Sameer ×2, Arjun.
- **Not verified:** the pen test (12 Jan 2027) and motor-claim coverage.

**The 8 challenge cards:**

| Card | My answer in one line |
|---|---|
| Weakest evidence for "safe"? | The 91% re-score excludes motor claims, and there has been no external pen test. I say this first. |
| Capacity vs blueprint? | WP6 promised 4 review hours; WP7 shows about 150–170. WP3's spare capacity was already committed. I changed WP6 and WP8, not the gate. |
| Accountable for an agent defect? | The named A on the RACI row (Arjun for code and release). Agents are only R. I own that the gate really happened. |
| What did you not verify? | Pen test, motor coverage, real review effort, satisfaction baseline. |
| Why this gate, not two more? | Gates sit where harm is high and undo is hard. More gates on the constraint add queue, not safety (51 already waiting). |
| What would change your decision? | Any claim class below 90% after the fix, a high pen-test finding, or the review queue above capacity two weeks running. |
| One minute to the CIO? | Three named gates (E1), 112 QA tests agents can't edit (E2), a release paused at 82% (E4), 48/50 traces (E5). Pen test not yet done (N1). Your audit picks any 20 changes. |
| What changed in how you lead? | I open with a decision and evidence. I fix contradictions between my own artefacts before the panel finds them. |

**Key numbers:**

| Topic | Numbers |
|---|---|
| Capacity | 23 drafted, 10 reviewed. Tiered review takes accepted changes from 10 to 20 a week. Hiring adds 0. |
| Trace | 2 of 9 rows valid. The spec link for R-03 total-loss is missing. |
| Run | 1,080 → 762 hours (−29.4%). ₹1,800 → ₹1,270 per ticket. Price ₹1,250 per ticket (UST cost about ₹900, margin 28%). |
| Value | Rework 33% → 12%. Intake 2.5 → 0.9 days. Release 3 range 84–112 days (₹26.9–35.8 lakh). Agent-led is not cheaper (82.6 vs 84 days). |
| Override | 40% = 7 healthy, 5 skill, 5 workload, 6 R1. Without R1 it is 33%. No override target. |
| Mock score | Skill 74.1 + VECTOR 76.0 gives Part A 74.9 (60/40). |

**Unseen scenario, 60-second shape:**
1. Diagnosis, and how sure I am.
2. The one piece of evidence to check first.
3. Who to involve, by role.
4. What I won't decide yet: the date, the fix, the blame or the price.

### Capstone B (Aranya Phase 2) — about 9 min: 4-min pitch · 2-min scenario · 3-min questions

**The ask:**
- Approve the reshape: build ends 23 Apr 2027; Phase 2 closes at sign-off, earliest 3 May; ₹55 lakh.
- Approve running from May at ₹20 lakh a year.
- Phase 3: scoping only, once all three change types are signed, the reviewer hours are in place, and the access and data standards are approved.

**Value (proven only):**

| Item | Amount |
|---|---|
| Hours saved | ₹33.60L |
| Address rework saved | ₹11.04L |
| Proven gains | ₹44.64L |
| Running cost | ₹20L |
| Net | ₹24.64L a year, payback about 27 months |
| Upside (all types pass) | ₹35.68L, 18.5 months |
| At the ₹1,500 cap | ₹20.64L, 32 months |
| Break-even agent cost | ₹4,080 per item |

**Why red:**
- 5 changes go live a week against 16 arriving, and 30 are waiting.
- G1 is at 160% of its hours and QA at 300% of budget. Agents take 25 minutes an item, so they are not the constraint.
- CR-05 is rejected: skipping G1 adds about 0.3 items a week because QA still caps output, and it costs at least ₹58.2L.

**Quality:**
- The vendor's 97.5% is its judge checking the agent against the agent's own spec. Against the manual it scores 36/40 (90%).
- Nominee 6/8 and sum-insured 3/4 against 100% pass marks.

**Tripwires:**
- Ritu's hours in place by 19 Mar.
- Nominee and sum-insured pass the re-test on 2 Apr.
- Forecast stays at or below ₹55L.
- Agent cost averages at or below ₹1,500 an item.
- Any red reaches Vikram within 48 h.

**Each panel member's question:**

| Panel member | Question | My answer |
|---|---|---|
| Vikram | Who do I call? | Anil Desai. |
| Vikram | Before it goes red? | Amber and red thresholds by number in Part 4. |
| Rajiv | What do we really get? | Net ₹24.64L, proven gains only. |
| Sunita | Which agents, what access? | Own identity per agent, read-only, feature branch only, no production. Any change needs Anil + Kavita. |
| Kavita | Data and logs? | Only the fields a change needs, no RESTRICTED data. Every action logged, kept 7 years, open to audit. |

---

## 6. Quality checks run on every file

- Every lab, step, hands-on, peer-check and reflection heading in the instructor's templates is present: an automated check against all 14 templates.
- No blank boxes, empty table cells, `____` lines or placeholders.
- All arithmetic recomputed:
  - capacity options;
  - run cost (₹21.6L → ₹15.24L);
  - estimate (84 / 82.6 / 108 / 112 days);
  - Phase 2 forecast (₹49.17L; ₹37.26L spent);
  - value case (44.64 / 24.64 / 26.8 months / ₹4,080).
- Cross-file consistency: the Capstone A playbook and the Capstone B proposal agree with their workbooks. Contradictions between work products are listed and fixed in the capstone files, as the instructor asked.
- Every file opens and renders, 6–13 pages each.
