# Meridian Loan Processing — Agentic Loan Intake

**Author:** John Lenny Tejada
**Event:** yconic Agentic Ascent 2026
**Submission:** Week 1
**Date:** May 3, 2026

---

## What This Is

A working agentic loan intake automation for Meridian Financial Group, a regional bank in Providence, Rhode Island. PDFs land in a watched Google Drive folder. The system extracts nine fields with a custom-trained Document Understanding model, an LLM-based agent applies five priority-ordered routing rules, and a confidence-gated BPMN gateway dispatches each application to one of four final states.

This is the Week 1 deliverable for a 21-day, 3-weekend agentic automation hackathon. Weeks 2 and 3 extend this into a multi-agent vertical solution covering claims adjudication and an outcomes dashboard.

---

## The Flow at a Glance

```
Loan-Inbox  →  Extract  →  Agent  →  Gateway  →  Auto Approve     →  Loan-AutoApproved
                                              →  Auto Reject      →  Loan-AutoRejected
                                              →  Review  →  Reviewer Approves  →  Loan-ManualReview
                                                        →  Reviewer Rejects   →  Loan-Rejected
```

Five Drive folders, four final states, one trigger, two human-decision points (one for the agent, one for the reviewer).

---

## What's in This Submission

| File | What it is |
|---|---|
| `SDD_Meridian_LoanIntake.docx` | **Solution Design Document.** The primary architectural artifact. 8 sections covering business context, system architecture, design decisions, governance, validation, and known limitations. Read this first. |
| `Strategic_Context_Note.docx` | **One-page memo** defending the choice of Studio Web + Agents over the traditional Studio Desktop + REFramework pattern. |
| `TestResults_GovernancePack.md` | **Test evidence** for the four routing paths plus governance observations on auditability, Fair Lending posture, and adverse-action readiness. |
| `Demo_Script.md` | **Five-minute video script** with timing markers for the demo recording. |
| `README.md` | This file. |
| `LA-2026-TEST-APPROVE.pdf` | Test PDF engineered to trigger the auto-approve path. |
| `LA-2026-TEST-REJECT.pdf` | Test PDF engineered to trigger the auto-reject path. |
| `LA-2026-TEST-MANUAL.pdf` | Test PDF engineered to trigger manual review (mid-credit, contractor). |
| `LA-2026-TEST-HIGHVAL.pdf` | Test PDF engineered to trigger high-value review (loan over $500K). |
| `Process.bpmn` | The Maestro BPMN process definition. |

---

## Platform Components Used

| Component | Used for |
|---|---|
| Studio Web | Workflow authoring (BPMN + RPA) |
| Maestro | Top-level orchestration |
| Document Understanding | Custom-trained loan extractor (91% Project Score) |
| AI Agents | LLM-based decision agent on GPT-5.4 |
| Action Center | Human-in-the-loop review |
| Integration Service | Google Drive trigger and file movement |
| Orchestrator | Job execution |
| Data Fabric | LoanApplication entity with 13 fields, persisting all 4 routing decisions |

---

## Quick Architecture Reference

**Trigger:** Google Drive `FILE_CREATED` event filtered to PDFs in `Loan-Inbox`.

**Extract:** Studio Web RPA workflow downloads the file and submits it to Document Understanding's `Loan Application` document type. Nine fields returned: `ApplicantName`, `ApplicationID`, `SubmittedDate`, `LoanAmount`, `LoanPurpose`, `CreditScore`, `AnnualIncome`, `EmploymentStatus`, `State`.

**Reason:** Loan Decision agent applies five priority-ordered rules:

1. Missing data → manual-review (confidence 1.0)
2. Loan amount > $500K → high-value-review (confidence 1.0)
3. Credit < 620 OR income < $30K → reject (confidence 0.95)
4. Credit ≥ 720 AND DTI ≤ 0.35 AND employed → auto-approve (confidence 0.85–0.95)
5. Default → manual-review (confidence 0.7)

**Route:** Exclusive gateway with confidence-gated conditions:

- Auto-approve fires only if `queue == "auto-approve" && confidence >= 0.7`
- Auto-reject fires only if `queue == "reject" && confidence >= 0.9`
- Anything else (including low-confidence auto-decisions) falls through to manual review

**Final state:** Encoded by physical folder location, not metadata. This makes operational metrics (STP rate, agent-human agreement) directly measurable from folder counts.

---

## Key Design Decisions

| Decision | Why |
|---|---|
| Studio Web + Agents over Studio Desktop + REFramework | The agentic-era problem has agentic-era solutions. Detailed in the Strategic Context Note. |
| Asymmetric confidence thresholds (0.7 approve, 0.9 reject) | Wrongful auto-rejection causes customer harm and Fair Lending exposure; auto-approval is recoverable downstream. |
| Five-folder routing | Final state encoded as physical location, making STP rate and agent agreement directly measurable. |
| Confidence-based fallback to manual review | Preserves agent reasoning while preventing unsafe automation under uncertainty. |
| State field captured but excluded from routing | Available for Fair Lending demographic reporting; explicitly excluded from the agent's decision logic. |
| Data Fabric persistence on every routing decision | All 4 paths (auto-approve, auto-reject, manually-approved, manually-rejected) write to the LoanApplication entity with a distinct CurrentStatus value. This makes agent vs. human disagreement directly measurable and provides the data foundation for Week 2's outcome dashboard and Companion App without rework. |

---

## Validation Summary

Four engineered test PDFs, each designed to deterministically trigger one routing path. **4/4 passed end-to-end including Data Fabric persistence.** Document Understanding extracted all nine fields correctly across all four PDFs. The agent produced structurally valid output with calibrated confidence values matching the system prompt's specification. Each test produced a record in the LoanApplication entity with the correct CurrentStatus value. See `TestResults_GovernancePack.md` for full evidence.

---

## How to Reproduce

1. Open `Process.bpmn` in UiPath Studio Web's Maestro designer.
2. Verify the trigger is bound to your Google Drive `Loan-Inbox` folder ID.
3. Verify the four destination folder IDs are configured (`Loan-AutoApproved`, `Loan-AutoRejected`, `Loan-ManualReview`, `Loan-Rejected`).
4. Click Debug.
5. Drag any of the four `LA-2026-TEST-*.pdf` files into your `Loan-Inbox` folder.
6. Watch the BPMN canvas and verify the file lands in the expected destination folder.
7. For the two manual review test cases, complete the Action Center task to see the file move to its final folder.

Approximate end-to-end runtime: 20-30 seconds per PDF for auto paths, plus reviewer time for manual paths.

---

## Week 1 Scope

**Shipped in Week 1:**
- 4-path BPMN routing with confidence gates
- Document Understanding extractor (91 Project Score)
- Loan Decision agent on GPT-5.4
- Action Center review interface with approve/reject actions
- 5-folder Drive state machine
- **Data Fabric `LoanApplication` entity with persistence on all 4 routing decisions** — every application written to the entity with its CurrentStatus (`auto-approved`, `auto-rejected`, `manually-approved`, `manually-rejected`)
- Five document deliverables (SDD, Strategic Note, Test Results, Demo Script, README)

**4/4 routing paths validated end-to-end with Data Fabric writes confirmed.** See `TestResults_GovernancePack.md` for evidence including the record set screenshot.

**Stretch achieved:** Data Fabric integration was originally scoped for Week 2 alongside claims work. It was pulled forward into Week 1 after solving a tenant-scope configuration issue (entity recreated without role-based record access toggle to enable tenant-level API resolution). Documenting this as part of the Week 1 governance trail.

**Remaining for Week 2:**
- Loan Officer Companion App (attended dashboard reading from the LoanApplication entity)
- Error handling path (agent timeouts, malformed responses)
- Idempotency check (duplicate upload prevention)

---

## Known Limitations

Documented in full in the SDD and Test Results pack. Briefly:

- High-value-review and standard manual-review currently share the Action Center queue. Tagged differently in agent output but workflow is identical.
- No error path. Agent failures terminate the workflow rather than escalating to human review. Week 2 priority.
- No idempotency check. Duplicate uploads trigger duplicate processing. Week 2 priority.
- Single LLM provider. Week 2 will add a second provider via MCP.
- Companion App (loan officer dashboard reading from Data Fabric) deferred to Week 2.

---

## What's Coming in Week 2 and Week 3

**Week 2 (Days 8–14):** Claims adjudication BPMN paralleling the loan flow, second decision agent, MCP-based external LLM integration, AI Trust Layer instrumentation, governance packet, 1,500-word reflection essay including a "what I'd refuse to automate" position. Loan Officer Companion App reading from the existing LoanApplication entity. Error handling and idempotency.

**Week 3 (Days 15–21):** Four-agent vertical solution (orchestrator + loans + claims + fraud detection), two MCP integrations, outcomes dashboard with cycle time / accuracy / STP rate / confidence distribution / intervention rate (sourced directly from the Data Fabric records persisted in Week 1), 2,500-word strategic memo, ten-minute executive presentation.

---

## Contact

John Lenny Tejada
yconic Agentic Ascent 2026 — Week 1 Submission
