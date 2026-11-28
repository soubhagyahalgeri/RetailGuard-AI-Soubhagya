# RetailGuard AI — Team KRA (Key Result Areas)

> Who owned what, what each person delivered, and where to find the evidence in this repository.
> Back to [README](../README.md) · Full requirements in the [PRD](PRD.md)

| Field | Details |
|---|---|
| Project | RetailGuard AI — inventory anomaly investigation assistant |
| Hackathon / track | Finance, Fraud Detection & Risk Intelligence |
| Team size | 5 members |
| Team Lead | Soubhagya Halgeri |
| Live app | https://retailguardai-zeta.vercel.app |
| Demo video | https://www.loom.com/share/31d1db4d5eba4f21b52a9ac58c8a8977 |

**Status key:** ✅ Delivered (evidence linked) · 🔄 In progress · ⬜ To confirm

---

## 1. Team at a glance

| Member | Role | Primary KRA | Supporting KRA |
|---|---|---|---|
| Soubhagya Halgeri | Team Lead · Business / Product Lead | Requirements, business rules, scope and demo narrative | UAT and stakeholder decisions |
| Anju Abhilash | Data & Analytics | Synthetic dataset, variance logic and reference results | Evidence payload for the AI brief |
| Logeshwari | AI Engineer · Application & Deployment | n8n pipeline, Lovable dashboard integration and deployment | Automation and error handling |
| Triveni G | QA & AI Evaluation | Test plan, invalid-input cases, AI brief evaluation | Regression and release readiness |
| Nagashree V | User Research & Adoption | Persona review, walkthroughs and user guidance | Documentation and presentation |

---

## 2. KRA detail by member

### Soubhagya Halgeri — Team Lead · Business / Product Lead

| Key Result Area | Deliverables | Success measure | Evidence | Status |
|---|---|---|---|---|
| Requirements & scope | PRD, 3 MVP user stories with acceptance criteria, goals / non-goals | PRD agreed by all 5 members | [PRD](PRD.md) | ✅ |
| Business rules | Expected-stock, shortage and review-threshold rules (BR-01 to BR-07) | Rules approved before build | [PRD §5](PRD.md#5-domain-context-and-data) | ✅ |
| Team coordination | Lane ownership, 4-week roadmap, risk log | Each member has a named lane and owner for every risk | [PRD §7, §10](PRD.md#7-strategy-lanes-and-team-ownership) | ✅ |
| Demo & submission | Demo narrative, final video, KRA sheet | Submission delivered on time | [Demo video](https://www.loom.com/share/31d1db4d5eba4f21b52a9ac58c8a8977) | ⬜ |

### Anju Abhilash — Data & Analytics

| Key Result Area | Deliverables | Success measure | Evidence | Status |
|---|---|---|---|---|
| Synthetic dataset | Inventory dataset with case IDs, store and product fields | Columns match the PRD data dictionary | [`src/data/sample-cases.json`](../src/data/sample-cases.json) | ⬜ |
| Variance logic | Expected closing stock and inventory variance calculations | Results match manual reference cases | [`src/lib/case-rules.ts`](../src/lib/case-rules.ts) | ⬜ |
| Reference results | Expected-results file and worked examples | Used by QA as the source of truth | _add link_ | ⬜ |

### Logeshwari — AI Engineer · Application & Deployment

| Key Result Area | Deliverables | Success measure | Evidence | Status |
|---|---|---|---|---|
| n8n automation pipeline | Trigger → HTTP data ingestion → Extract From XLSX → JavaScript rules engine → KPI summary → POST to Lovable | End-to-end run completes on the dataset | [n8n workflow](../workflows/README.md) · [README workflow section](../README.md#-n8n-workflow) | ✅ |
| AI investigation output | AI-generated explanation and recommended next checks per flagged case | Output uses only supplied case data | Dashboard Case Explorer | ✅ |
| Dashboard integration | Secure push endpoint (`/api/public/receive-summary`) with shared-key auth | Unauthorised payloads rejected | [`receive-summary.ts`](../src/routes/api/public/receive-summary.ts) | ✅ |
| Deployment | Lovable app exported to GitHub and deployed on Vercel | Public demo URL works | [Live app](https://retailguardai-zeta.vercel.app) | ✅ |

### Triveni G — QA & AI Evaluation

| Key Result Area | Deliverables | Success measure | Evidence | Status |
|---|---|---|---|---|
| Test plan | Functional and negative test cases, including invalid rows | Planned tests executed and logged | [`src/test/`](../src/test/) | ⬜ |
| Calculation checks | Assertions on expected stock, variance and thresholds | No silent wrong calculations | [`case-rules.test.ts`](../src/test/case-rules.test.ts) | ⬜ |
| AI brief evaluation | Review of sample AI briefs for accuracy, uncertainty and safe language | No fraud verdicts or invented numbers | _add link_ | ⬜ |
| Defect log | Issues found, owner and resolution | All critical defects closed before demo | [Incident summary](../README.md#errors-encounteredincident-summaryresolution) | ⬜ |

### Nagashree V — User Research & Adoption

| Key Result Area | Deliverables | Success measure | Evidence | Status |
|---|---|---|---|---|
| Persona validation | Store Operations Manager and Audit Analyst personas reviewed | Personas reflected in dashboard flow | [PRD §4](PRD.md#4-users-personas-and-use-cases) | ⬜ |
| Usability walkthroughs | 3–5 walkthrough notes with issues recorded | Issues logged, not satisfaction claims | _add link_ | ⬜ |
| User guidance & presentation | User guide, presentation coordination | Reviewer can use the app without help | _add link_ | ⬜ |

---

## 3. Collaboration map

```mermaid
flowchart LR
  S[Soubhagya<br/>PRD & rules] --> A[Anju<br/>Data & variance logic]
  A --> L[Logeshwari<br/>n8n pipeline & dashboard]
  L --> T[Triveni<br/>QA & AI evaluation]
  T --> N[Nagashree<br/>User walkthroughs]
  N --> S
```

---

## 4. Responsible AI commitments (shared by all members)

- Anomalies are **flagged for review**, never labelled as confirmed fraud or theft.
- The AI only uses validated case data; every flagged case keeps its source record IDs.
- All data is synthetic; no real customer or employee data is used.
- The manager makes every final decision; AI suggestions are advisory.

---

_Last updated: November 2026 · Maintained by the Team Lead_
