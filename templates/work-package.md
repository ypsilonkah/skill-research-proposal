# Work Package Template (6-Element Anatomy)

Copy and adapt. Every Work Package in a Research Plan should contain these six elements in this order. Each WP is anchored to 1–2 SMART Objectives. Numbering must be consistent with the Finance Plan (e.g. WP 3.1 ↔ Objective 3.1 ↔ Cost 3.1 ↔ Method 3.1).

---

## Template

```markdown
### WP<n>: <Goal-oriented Title — echoes keywords from Description of Work>

**Objective(s):** <One or two SMART objectives; cross-reference Obj n.1 / n.2>
  - S: ...
  - M: ...
  - A: ...
  - R: ...
  - T: ...

**Work partner(s):** <Name, institute, role; justify why essential; or "n/a (single applicant)">

**Description of Work (Methods):**
<2–4 paragraphs. Brief justification (why this WP is necessary and how it serves the
overall Aim) followed by the methods. Apply the "less-is-more" rule for established
methods; expand for innovative or controversial methods. Avoid "sledgehammer to
crack a nut" choices — justify every technique.>

**Deliverable(s):** <Concrete, tangible output(s) — protocol, report, database,
testable hypothesis, dataset, software tool. Each passed to a downstream WP or to
the impact activity.>

**Milestones (in time order):**
- M<n>.<a>: <Decision point — e.g. "samples acquired and quality-validated">
- M<n>.<b>: <Decision point — e.g. "analysis complete, results reviewed">
- M<n>.<c>: <Decision point — e.g. "candidate biomarkers selected for next WP">

**Contingency:** <If relevant: what happens if a milestone is not met; which
Plan-B branch kicks in. Apply the positive-clause-at-end sentence structure.>

**Links:** Objective <n.1> • Cost <n.1> • Method <n.1> • Impact <n.1>
```

---

## Worked Example (synthetic — illustrative only)

> Adapted from the handbook's biomarker-selection WP example (lines 899–924).

### WP3: Biomarker Selection

**Objective:** Select candidate biomarkers for downstream validation in WP4 (Obj 3.1).
  - **S:** Identify 10–20 candidate protein biomarkers discriminating patient groups X and Y.
  - **M:** Differential abundance ≥ 2-fold, p < 0.01 after multiple-testing correction.
  - **A:** Host institute has mass spectrometry infrastructure and the preliminary data show feasibility.
  - **R:** Directly addresses Aim 1 (decision tool for therapy prediction) and is relevant to the funder's call on personalised medicine.
  - **T:** Completed by month 18.

**Work partners:** Host Institute Proteomics Core (50% FTE); PI (20% FTE for design and analysis).

**Description of Work (Methods):**
We will analyse plasma samples from 60 patients (30 per group, age- and sex-matched) using data-independent acquisition mass spectrometry according to Schmidt and Meyer (2000). Sample preparation follows the SOP established in WP2. To justify method choice: shotgun proteomics is sufficient for the relative quantification of dozens of proteins in a mixed sample, and a dedicated SRM protocol is not warranted because the specific isoform resolution SRM offers is not required at this discovery stage.

**Deliverable:** Ranked list of 10–20 candidate biomarkers, passed to WP4 for targeted validation.

**Milestones:**
- M3.1: Sample acquisition complete and quality-validated (month 12).
- M3.2: Mass-spectrometry measurements complete (month 15).
- M3.3: Statistical analysis complete; candidate list finalised (month 18).

**Contingency:** Although the success of all Work Packages in our planned research cannot be guaranteed, our research plan is adaptable to unexpected outcomes. As an alternative in case the data-independent acquisition approach yields fewer than five candidates (a situation we judge to be very unlikely based on preliminary data), we plan to apply a targeted SRM protocol on the top 50 proteins to be completed by month 21.

**Links:** Objective 3.1 • Cost 3.1 • Method 3.1 • Impact 3.1

---

## Anti-Patterns to Flag in a Review

- **WP without all six elements** — most commonly missing Milestones or Deliverables.
- **Title describes the *process*, not the *outcome*** — e.g. "WP3: Mass Spectrometry" ❌ vs "WP3: Biomarker Selection" ✅.
- **Objective is a research activity, not a SMART goal** — e.g. "do mass spec" ❌ vs "identify 10–20 candidates with ≥2-fold change, p<0.01" ✅.
- **Milestones described as tasks, not decision points** — e.g. "M3.1: run mass spec" ❌ vs "M3.1: results reviewed and quality accepted" ✅.
- **No contingency** for high-risk WPs (innovative methods, scarce samples, novel statistics).
- **Numbering inconsistent with Finance Plan** — breaks the cross-referencing contract.
- **Methods unjustified** — picking mass spec over Western blot without saying why; the reviewer assumes "sledgehammer to crack a nut".
