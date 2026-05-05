# aRTy Disposition Quality Reference

This is the reference the aRTy Disposition Coach draws on when answering staff questions. It defines the resolution types, the state machine, and what a good vs. bad disposition looks like.

---

## 1. Resolution-type catalog

When a staff member submits a disposition in aRTy, they pick exactly one `resolution_type` from this dropdown:

| Resolution type | Use when | Pair with action_taken that says |
|---|---|---|
| **Corrected in Report** | Report draft was edited to address the finding | Where in the report (page, paragraph, schedule) and what evidence supports the change |
| **Corrected in Working Papers** | Supporting WPs were edited; report unchanged | Which WP tab, what tickmark or recon line, what evidence |
| **Noted for Client Advisory** | No current-period fix; client will be advised going forward | What the advisory will say and when (e.g., delivery in cover letter, in management letter, in next year's planning) |
| **Will Not Fix** | Staff disagrees but accepts the finding stands | Defensible reason; expectation of reviewer escalation |
| **N/A — Not Applicable** | Finding does not apply (false positive, out of scope, wrong severity, wrong recommendation) | A classifier keyword: "wrong severity" / "false positive" / "outside scope" / "recommendation wrong" + reason |

---

## 2. State-machine cheat sheet

Each finding moves through these states. Staff actions depend on state.

| State | Who can act | What action is allowed |
|---|---|---|
| **Open** | Staff | Submit a disposition (→ Staff Done) |
| **Staff Done** | Reviewer | Approve / Return / Escalate |
| **Returned** | Staff | Submit a new disposition that addresses the reviewer's specific comment (round increments) |
| **Escalated** | Partner (Joel) | Sign off or send back |
| **Approved** | Partner (Hard only) | Sign off (→ Closed) |
| **Closed** | — | Locked. Reopen via dedicated workflow. |

**Soft findings** auto-Close on reviewer Approve.
**Hard findings** require Partner sign-off after reviewer Approve.

---

## 3. Worked examples

### 3.1 GOOD — Hard correction with citation

**Finding (Hard):** "VAT input tax claimed on services invoices was understated. Per Sec. 110(A)(2), input VAT on services is creditable upon payment. The trial balance shows ₱350,000 input VAT, but supporting invoices total ₱450,000."

**Disposition:**
```
Resolution type: Corrected in Report
Action taken: Amended Schedule 1(B) of VAT computation, page 12, line 4(b)
to reflect input VAT of P450,000 (was P350,000). Reconciled to supporting
invoices CR-2025-0812 through 0914 (service invoices, July-September
2025). Citation per source report footnote 7 (Sec. 110(A)(2) NIRC) —
verified against report; not paraphrased.
```

**Why it works:**
- Specific location: "Schedule 1(B), page 12, line 4(b)"
- Specific evidence: invoice range "CR-2025-0812 through 0914"
- Citation passed through from the source report — staff did not invent it
- Length well above 50 characters
- Severity-fit: Hard finding got a concrete correction

---

### 3.2 GOOD — Soft note (advisory)

**Finding (Soft):** "Client's VAT filings have been consistently filed on the 25th of the following month, which is the deadline. While compliant, leaving no buffer creates risk if BIR portal issues arise. Recommend earlier filing schedule."

**Disposition:**
```
Resolution type: Noted for Client Advisory
Action taken: Added to management letter draft (Section 3, Operational
Recommendations) — to advise client to target VAT filings 5 business days
before the 25th statutory deadline as a buffer against BIR eFPS portal
outages. No current-period correction; forward-looking only. Confirmed
delivery in next year's planning meeting (target: Q1 2027 kickoff).
```

**Why it works:**
- Severity-fit: Soft finding routed to advisory, not corrective action
- Specific delivery vehicle: "management letter draft, Section 3"
- Specific timing: "5 business days before 25th", "Q1 2027 kickoff"
- Forward-looking framing — no false claim that anything was fixed in current period

---

### 3.3 GOOD — Rejection (false positive, out of scope)

**Finding (Hard):** "Affiliate company XYZ Holdings Inc. filed a separate VAT return showing input tax credits of ₱1.2M. These have not been considered in the current consolidated review."

**Disposition:**
```
Resolution type: N/A — Not Applicable
Action taken: Outside scope — engagement letter section 2.3 limits review
to the parent entity ABC Corp. only. XYZ Holdings is a separate audit
client under a separate engagement (engagement code XYZH-IT-2025).
Cross-entity transactions are not part of the current scope. No
disposition needed; finding should be closed as out-of-scope.
```

**Why it works:**
- Uses the classifier keyword: "outside scope"
- Cites the engagement letter section that establishes scope
- Names the separate engagement so the reviewer can verify
- Not a vague "this doesn't apply" — gives the reviewer the basis to close it cleanly

---

### 3.4 GOOD — Rejection (wrong severity)

**Finding (Hard):** "Client did not file BIR Form 1604E for the second quarter. Penalty exposure: ₱1,000 per Section 250 NIRC."

**Disposition:**
```
Resolution type: N/A — Not Applicable
Action taken: Wrong severity — this should be Soft, not Hard. The penalty
exposure of P1,000 is below the firm's Hard threshold (PHP 50,000 per
RT&Co compliance manual section 4.2). The non-filing is real and should
be flagged, but as a Soft observation. Recommend reviewer downgrade and
the finding be re-disposed as "Noted for Client Advisory" with advice on
the late-filing penalty exposure for client's records.
```

**Why it works:**
- Uses the classifier keyword: "wrong severity"
- Does NOT silently downgrade — explicitly asks the reviewer to re-classify
- Cites the firm's threshold rule
- Confirms the underlying finding is real (just mis-tagged)
- Suggests the next step rather than leaving it unresolved

---

### 3.5 GOOD — Deferral with documented condition

**Finding (Hard):** "Deferred tax asset of ₱2.4M recorded for net operating loss carry-over. Documentation supporting the timing of expected utilization is incomplete."

**Disposition:**
```
Resolution type: Corrected in Working Papers
Action taken: Deferred pending receipt of client's 2026-2028 forecasted
taxable income schedule, expected by 2026-06-15 per email request to
client CFO dated 2026-05-04. Working paper WP-DTA-02 has been updated
with placeholder note and the request log. Will re-disposition once the
schedule is received and the recoverability assessment is finalized.
```

**Why it works:**
- Specific condition: "2026-2028 forecasted taxable income schedule"
- Absolute date: "expected by 2026-06-15"
- Trace evidence: "email request to client CFO dated 2026-05-04"
- WP placeholder noted: "WP-DTA-02 updated with placeholder + request log"
- Commits to re-disposition once the trigger event happens

---

### 3.6 BAD — verbatim trivial (annotated)

**Finding (Hard):** "VAT input tax claimed on services invoices was understated."

**Bad disposition:**
```
Resolution type: Corrected in Report
Action taken: Updated.
```

**What's wrong:**
1. Length is 8 characters — under the 50-character threshold. aRTy's ML will classify this as `accepted_verbatim`, providing zero teaching signal.
2. No location reference — the reviewer can't tell where in the report the change landed.
3. No evidence anchor — no invoice number, schedule line, or supporting trace.
4. Will almost certainly come back as Returned with a `no_evidence` or `vague_response` reviewer comment.

**What it should look like:** see example 3.1 above.

---

## 4. Returned-comment recovery patterns

When a finding comes back as Returned, the reviewer's comment usually maps to one of these classifiers (this is what aRTy's ML uses internally):

| Reviewer's comment includes | Classifier | What the staff's next-round disposition must do |
|---|---|---|
| "severity wrong", "should be soft/info", "over-classified" | severity_wrong | Either accept the corrected severity and re-dispose accordingly, OR push back with the firm's threshold rule explicitly cited |
| "false", "incorrect", "wrong", "not applicable", "n/a" | false_positive | Provide the specific factual basis the reviewer disputed (don't repeat your prior reasoning — the reviewer already rejected it) |
| "scope", "outside", "not our" | scope_error | Cite the engagement letter section that establishes scope; if scope is unclear, escalate |
| "recommend", "suggest", "instead", "better" | recommendation_wrong | Address the alternative recommendation the reviewer proposed; either implement it or explain why your original is preferable |
| (other) | other | Treat as a generic objection — re-read the comment carefully and respond to the specific point raised |

**Key rule:** A returned finding's new disposition must answer the reviewer's *specific* objection. Do not re-explain the original disposition. The reviewer saw it and rejected it.

---

## 5. Hard vs Soft severity quick reference

| Severity | What it implies | Typical resolution_type |
|---|---|---|
| **Hard** | Material risk; must be addressed before report finalization. Requires partner sign-off. | Corrected in Report / Corrected in Working Papers, or N/A — Not Applicable with reasoned rejection |
| **Soft** | Observation worth noting; no material risk. Auto-closes on reviewer Approve. | Noted for Client Advisory most often; Corrected in Report or WPs if cheap to fix |
| **Info** | Informational only. No action expected. | Noted for Client Advisory (rare) |
| **OK** | No issue; no disposition needed. | (Should not reach disposition stage.) |

---

## 6. Length rule (the 50-character threshold)

aRTy's ML uses Dice-bigram similarity to classify staff dispositions:

- If `action_taken` is under 50 characters OR is too similar to the AI's `finding_text` (similarity ≥ 0.85), the disposition is classified as **accepted_verbatim** — meaning the system treats it as if the staff rubber-stamped the AI's wording.
- A disposition classified as `accepted_verbatim` provides **no teaching signal** for the ML, even if the reviewer approves it.
- A disposition with substance (≥ 50 chars and a substantive rewrite) is classified as **accepted_with_edits** — this DOES contribute to the ML's lessons learned.

**Practical implication for staff:** even when the AI's finding is correct and the fix is straightforward, write at least 50 characters describing **what was done, where, and with what evidence**. This is not bureaucratic padding — it's how the system distinguishes "real work was done" from "staff didn't read it."
