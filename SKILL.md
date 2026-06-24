---
name: research-proposal-handbook
description: Apply proven rules, tips, and strategies to research proposals, project outlines, and funding applications. Use when drafting, reviewing, or revising any proposal text — title, abstract, introduction, research plan, work packages, relevance & impact, budget, or CV/host-institute justification. Encodes the "sell your research" mindset, reviewer-aware writing style, assert-justify paragraph pattern, SMART objectives, conditional→definite rewrite rule, and common pitfalls.
version: 1.0.1
author: Yannick Kalff
license: MIT
---

# Research Proposal Handbook — Applied Rules for LLMs & Agents

## Overview

This skill encodes the rules, tips, and strategies to teach researchers to **sell** research — to write proposals that pass reviewers, fit funders' missions, and survive the ~20% grey-zone where grantsmanship tips the balance.

The skill is built for two modes:

1. **APPLY-TO-TEXT (default)** — the user provides draft text (their own project sketch, a co-author's draft, a submission from last cycle, …) and asks the agent to apply the rules. The user writes the scaffold; the agent reviews, edits, rewrites, and critiques against the handbook. **This is the default mode and the one that matches how this user works — they write project sketches themselves and only ask for review/edit, never unsolicited full drafts.**
2. **DIAGNOSTIC** — agent reviews a draft and produces a structured critique against the handbook's checklist. (Specialisation of mode 1.)

A third mode is technically possible but **not** the default and should only fire on explicit user request:

3. **GENERATIVE (on request only)** — agent drafts a proposal section from a brief provided by the user. Do not enter this mode proactively. The user writes the scaffold; do not produce a full draft unprompted.

**Support files:**

- `references/source-extract.md` — condensed knowledge bank with verbatim & near-verbatim passages from the handbook, each anchored to source line numbers. Use when you need to quote, paraphrase, or cite the original.
- `templates/work-package.md` — complete 6-element WP template (Title, Objectives, Partners, Methods, Deliverables, Milestones) with worked example and anti-patterns.
- `templates/abstract.md` — signal-phrase-assembled Abstract template with vocabulary and anti-patterns.

The single deepest rule from the handbook: **A proposal is predictive, optimistic, and addressed to a captive, busy, possibly non-expert reviewer — not a retrospective, cautious research article.** Every other rule derives from this.

## When to Use

- Drafting or reviewing any of: title, acronym, abstract, introduction, state-of-the-art, aim/objectives, research plan, work packages, contingency plan, relevance, impact, budget justification, host-institute justification, CV paragraph, or whole proposal.
- Reviewing a project sketch (SKIZZE.md style), funding application (DFG, BMBF, EU Horizon, NIH, ERC, NIH, Alexander von Humboldt, DAAD, EMBO, Marie-Curie, etc.), or fellowship application.
- Translating a manuscript's "we found X" framing into a proposal's "we will deliver X by method Y" framing.

**Don't use for:** journal-article writing (use academic-proofreading / research-paper-writing), pure proofreading of grammar only, or non-research pitches (sales decks, grant pitch to industry — different audience logic).

## Core Mental Shift: Proposals ≠ Articles

The handbook's Table 1 (lines 142–210 of the source MD) gives six contrasts. Apply them all:

| Dimension           | Research Article                             | Research Proposal                                                                |
| ------------------- | -------------------------------------------- | -------------------------------------------------------------------------------- |
| Perspective         | Retrospective — tells the story of past work | **Predictive** — imagines the course of future work                              |
| Expected outcome    | Author must NOT signal an expected outcome   | **Must state the expected outcome explicitly**; plan is optimised to deliver it  |
| Unexpected outcomes | Serendipity is woven into the narrative      | **Contingency plan required** ("plan B" for risks; exploit promising tangents)   |
| Deadline            | Arbitrary, often suggested by supervisor     | **Strict, non-negotiable** — late = dead, even by 5 minutes                      |
| Access to examples  | Hundreds of papers to model                  | **"Black box"** — few see successful/failed proposals; rules fill that gap       |
| Language            | Heavy proofreading, published widely         | **Title/Abstract are polished**; body may tolerate minor errors; clarity is king |

**Implication for the LLM:** when generating, lean into "we will…" / "our plan is…" / "the expected outcome is…". When reviewing, flag hedges like "we might find…" in proposal drafts and replace with commitments.

## The Reviewer Perspective (Purchase Funnel + Reading Modes)

The handbook models the reviewer as a **customer moving through a Purchase Funnel** (lines 92–115):

1. **Awareness** — familiarizes with the idea.
2. **Interest** — interest awakens.
3. **Evaluation** — weighs strengths/weaknesses.
4. **Decision** — decides it's worth funding.
5. **Action** — advocates in the committee.

Every section must be written so the funnel doesn't stall.

**Two reader types coexist (lines 226–249):**

- **Intensive reader** — primary reviewer, reads every sentence. Reward with literary quality.
- **Scanning reader** — secondary reviewer, skims first sentences. Reward with bold signal words, clear section headings, assert-justify paragraphs, formatting tricks (see §Formatting).

**Restate the overall aim repeatedly** — multiple entry points help a reviewer who reads in pieces, late at night, on a train (lines 281–298).

## The Definite-Form Rule (Critical Language Upgrade)

Replace every conditional/hedged statement with a definite commitment (lines 309–319). Examples from the handbook:

| Conditional (rejected)                                                                                                                       | Definite (rewrite)                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| "...could provide an opportunity..."                                                                                                         | "...provides an unusual opportunity..."                                                                  |
| "the PI may now have the opportunity, if funded, to piece together disparate parts of the research program..."                               | "to forge a truly integrative research program..."                                                       |
| "...possibly providing a picture..."                                                                                                         | "...providing a comprehensive picture..."                                                                |
| "If we receive the grant from YAFA then we could perform essential research in this exciting field. This would advance YAFA's mission of..." | "A YAFA grant will fund essential research in this exciting field and will advance YAFA's mission of..." |

**Spell-it-out rule (lines 320–331):** Do not let the reviewer "read between the lines". State the obvious. Example: a German applicant to a French host with EU mobility requirement must write "the applicant will relocate from Germany to France, thus fulfilling YAFA's mobility requirement" — not leave it for the reviewer to infer.

**Forbidden patterns to flag in any draft:**

- "could / might / may / possibly / perhaps / it is hoped that" in commitment contexts
- Cross-references to web pages, external appendices, or page numbers ("as explained on page 11")
- Strings like "as will be described in §1.4…" — make every section self-contained instead

## The Assert-Justify Paragraph Pattern

Every paragraph in proposal body text (except narrative bridges) follows this structure (lines 241–249):

1. **ASSERT** — first sentence carries the key message.
2. **JUSTIFY** — rest of the paragraph explains the message.

This is non-negotiable for body text. It serves scanning readers (who read only sentence 1) AND intensive readers (who feel immediately oriented).

## Section-by-Section Rules

### 1. Title (lines 1264–1326)

- **Goal-oriented, not project-describing.** Title the _outcome_, not the _journey_.
- Build from 4–5 keywords that capture the aim.
- Stand-alone — must be understood without the abstract.
- **Avoid:** question-form titles that the body then fails to answer; vague unspecific titles; over-hyped buzzwords; jargon or humour that alienates.
- **Working-title pattern:** "General description : Specific focus" — colon lets you refine the second half.
- Acronym (if required): pronounceable, memorable, no negative connotations.

### 2. Abstract (lines 1204–1262)

- **Disproportionate effort pays off here** — most-read section, often the only one read by all panel members.
- After completing all other sections, assemble by **selecting the most important sentence from each** and adding a signal word.
- Use **language signposts** for each element:
  - Unknown / question: _"There is an urgent need for… / Little is known about… / We hypothesise that…"_
  - Aim: _"The overall aim… / Our proposed research will advance the state-of-the-art by…"_
  - Objectives: _"To achieve this we will… / To this end we have formulated three objectives: (1)…, (2)…, (3)…"_
  - Methods: _"X will be studied using a novel… / To test this hypothesis we will analyse…"_
  - Relevance to funder: _"Our research will advance YAFA's funding mission in three ways. First…"_
  - Impact: _"These findings will provide the first… / The impact of this research is…"_
- **Abstract must answer WHAT, WHY, HOW, WHEN (if relevant), WHERE-WILL-IT-LEAD** — not just WHAT.
- Exclude jargon and field-specific acronyms.

### 3. Introduction (lines 585–765)

The Introduction must answer four questions, in this order:

1. **What is known?** (state-of-the-art, citing key refs and competitors' work)
2. **Why is it essential to close this gap?**
3. **What is unknown?** (gap-in-knowledge)
4. **What part of this gap will your research close?** AND **How?**

**State the Aim in the very first sentence** of the Introduction. Use a highlighted signal sentence like _"The overall aim of our planned research is to…"_ or _"Our proposed research will advance the state-of-the-art by…"_ (lines 608–614).

**State-of-the-art rules:**

- Cite key directing works, not everything (quality > quantity).
- Cite contradictory work AND your own competitors — don't suppress them.
- Cite your own work only if relevant; don't be arrogant or timid.
- Cite recent publications.
- Use _"To the best of our knowledge (following extensive literature and patent searches) our proposed approach is novel."_ when applicable.

**Preliminary results:** allowed if funder permits; clearly state significance for non-experts.

**Useful phrases:**

- Gap-in-knowledge: _"Despite X years of research into Y the … remains unknown / unclear / has yet to be determined / is needed / is essential."_
- Aim/Objectives: _"We propose to… / Our objectives are to… / We will test the hypothesis that… / Our goal is…"_
- Significance/Impact: _"…will contribute to… / provides insight into… / is useful for…"_

### 4. Research Plan (lines 767–1038)

The plan must demonstrate that the applicant:

- has a well-thought-out experimental strategy
- can do realistic time-planning
- uses methods they are expert in
- has access to all resources
- knows latest technical developments and is open to new approaches

The plan is **40–50% of total length** and must **link explicitly to the Finance Plan** via consistent numbering.

**Work Package (WP) anatomy — 6 elements per WP (lines 794–811):**

1. **Title** — short, goal-oriented, echoes keywords from Description of Work.
2. **Objectives** — SMART (see below).
3. **Work partner(s)** — if relevant.
4. **Description of Work / Methods** — see methods detail rule.
5. **Deliverables** — concrete, tangible outputs (protocol, report, database, testable hypothesis).
6. **Milestones** — critical decision points along the WP, ordered in time.

Generally 1–2 Objectives per WP. Emphasise one-to-one correspondence by keyword repetition.

**SMART Objectives (lines 839–861):**

| Letter | Criterion  | Question to answer                                           |
| ------ | ---------- | ------------------------------------------------------------ |
| **S**  | Specific   | What am I trying to achieve, clearly and unambiguously?      |
| **M**  | Measurable | Can the objective be quantified? How will success be judged? |
| **A**  | Achievable | Realistic given skills and resources available?              |
| **R**  | Relevant   | Relevant at all levels (project, programme, field, funder)?  |
| **T**  | Timed      | When will the objective be delivered?                        |

**Methods detail rule:** "less-is-more" — give enough to demonstrate competence and let reviewers critically evaluate. **Exception:** innovative or controversial methods need MORE detail to defend novelty.

**Never use a sledgehammer to crack a nut.** If methods are well-established: _"The analysis will be performed using mass spectrometry according to Schmidt and Meyer (2000)."_ If methods are novel: proof-of-principle needed.

**Visualisation:**

- **PERT chart** — WP interdependencies; check no isolated/redundant WPs.
- **Gantt chart** — duration and timing; show parallelism vs sequence.
- **Draw PERT first**, then Gantt (catches time-planning errors).
- Colour-blind safe; readable in B&W printouts.

### 5. Contingency Planning (lines 974–1000)

- Look for weaknesses in your own plan. If too close, ask a colleague.
- State any difficulty/limitation clearly + describe alternative plan B.
- For high-risk, high-innovative research, contingency planning can save the application.
- **Sentence structure:** put the positive clause at the end (independent clause).
  - ❌ _"Our research plan is adaptable to unexpected outcomes but the success of all Work Packages in our planned research cannot be guaranteed."_
  - ✅ _"Although the success of all Work Packages in our planned research cannot be guaranteed, our research plan is adaptable to unexpected outcomes."_
- Useful pattern: _"As an alternative in case no novel candidate genes are discovered (a situation we judge to be very unlikely), we plan to…"_
- Useful pattern: _"If our experiments are successful as defined by our specified criteria we will proceed to WPs 4–6. If unsuccessful, we will pursue the alternative research strategy outlined in WPs 7–9."_

### 6. Relevance & Impact (lines 1040–1198)

**Relevance is multi-level:**

- To your research field / broader scientific community
- To wider society
- To the funder's mission AND the specific call's keywords
- To your own career plans

**Use the funder's exact keywords** — don't invent synonyms. Demonstrate alignment with the call.

**Impact is multi-level (lines 1087–1102):**

- Your field / project
- Science & society in general
- The funding programme (funder's view)

Put the research question in the context of: filling a gap-in-knowledge, solving a practical problem, advancing a field, wider implications for related problems, knowledge/technology transfer, commercial applications.

**Impact for non-expert reviewer (lines 1118–1121):**

- State what feels obvious — it may not be obvious to a reviewer from another discipline.
- Avoid unnecessary technical terms and acronyms in this section.

**Measure impact with concrete indicators (lines 1141–1150):**

- Publications in high-impact peer-reviewed journals
- Software tools, protocols, guidelines released
- Patent applications
- Policy changes
- Spin-off companies
- Research infrastructures
- Improved institutional capacity

**Use statistics to describe scale** — quantify the problem (e.g. prevalence, budget, mortality).

**Avoid clichés:**

- ❌ _"will shed light on"_
- ❌ _"will lead to a paradigm-shift in the field"_ (rarely justified)
- ✅ Specific, quantified, falsifiable claims.

**Useful impact phrasing:**

- _"These findings will have direct consequences on numerous aspects of human health…"_
- _"This research will build bridges between basic research and clinical applications."_
- _"The research outputs will potentially lead to an estimated X–Y% decrease in child mortality in the Sub-Saharan region."_

### 7. Financial Planning / Budget Justification (lines 1333–1474)

Distinguish eligible vs ineligible costs. Direct vs indirect (overhead).

**Ineligible (do not request):**

- Provisions for future losses or debts
- Currency exchange losses
- Bank transfer costs
- Default/reminder charges
- Costs during project suspension
- Costs reimbursed by other projects
- Costs outside the official project period

**Direct cost categories:** salaries, travel, equipment, consumables, subcontracting. Each must be: indicated, project-related, incurred by beneficiary, verifiable, reasonable/justified.

**Personnel:**

- Apply for gross salary including employer contributions; get exact figures from host admin pay scales.
- Be realistic — don't request many positions for work one person could do.
- TA positions require special justification (specific repetitive method, work not coverable by host institute).
- Justify Postdoc over PhD when relevant.

**Equipment:**

- Durable (>€500 typically) vs consumable (<€500) — check funder's precise definition.
- Standard equipment should be at host institute — only request extras with strong justification.
- Three supplier quotes + add sales tax.
- Shared instruments funded only proportionally; document usage carefully.

**Subcontracting:** only if cheaper, faster, more reliable, or less time-consuming. Excessive subcontracting implies you are not an expert.

**Travel:** realistic, justified by key conferences. Excessive travel looks like enthusiasm for talking over doing.

**Budget honesty:** Equally distributed budgets signal lack of thought. Too-modest budgets lose funding you can't reclaim later. Over-budgeting invites cuts.

### 8. Collaborations (lines 1476–1512)

A collaboration must be **real and fruitful**, not "marriage of convenience".

**Justify each partner:**

- Essential to project success
- Eligible throughout the project
- Has the expertise

**Visible red flags:**

- Partner assigned to a WP loosely connected to others (visible in PERT chart)
- Partner role described vaguely
- No letter of commitment

Agree on authorship and IP early (planning phase), not after award.

### 9. Biography & Host Institute Justification (Appendix A, lines 1582–1636)

**CV / qualification paragraph:**

- Avoid third person — use **"I"** (not _"The applicant's work…"_).
- Use "not only… but also…" construction for two qualifications: _"I have expertise not only in confocal microscopy but also in fluorescent in situ hybridisation."_
- Tailor CV content to the specific funding programme.

**Host institute justification (for fellowships):**

- _"X is an internationally recognised laboratory in the field of Y."_
- _"As a recognised centre of excellence in the field of X, institute Y offers all the necessary infrastructure to perform the planned research."_
- Link institute strengths to your specific research needs (e.g. teaching for recruiting PhDs; established research group at the intersection you target).

### 10. Formatting (Appendix B, lines 1638–1698)

Formatting compliance is **non-negotiable** — many reviewers will discard pages beyond the limit.

**Required discipline:**

- Font, spacing, margins per the call.
- Page/word limits strictly observed — don't try to smuggle content into appendices.
- Consistent cross-referencing numbering (e.g. WP 3.1 ↔ Objective 3.1 ↔ Cost 3.1 ↔ Method 3.1 ↔ Impact 3.1).
- Sub-numbering for multiple methods per objective (Method 3.2.1, 3.2.2, …).

**Formatting tricks (allowed within requirements):**

- Highlight key signals in **bold / italics / underline**.
- Restate key points throughout.
- Wider margins and spacing for readability.
- Use sub-numbering consistently.

### 11. Common Pitfalls (lines 1514–1577)

**Administrative:**

- Missed deadline
- Format non-compliance
- Poor structure / no logical flow
- Writing only for expert reviewers
- Incomplete documentation (no appendices-as-substitute)
- Unrealistic finance or timeline
- Weak publication record

**Aim:**

- No clear aim or direction
- Aims not justified by budget
- Aims not realistic given timeline
- Aim not reflected in the Research Plan

**Significance / Relevance:**

- Relevance not obvious
- Competitor work not discussed
- Redundant / duplicate research
- Insufficient technical detail
- Routine application of known techniques

**Appropriateness of funding:**

- Could be financed by institutional funding
- Too "close to market" — should be industry-funded

**Young-researcher-specific errors:**

1. Goals unrealistic, proposes too much
2. Research priorities not clearly defined
3. Timeline unrealistically ambitious
4. Budget underestimates costs
5. Literature review superficial / uncritical
6. Fails to compensate for lack of experience with pilot data / preliminary results

**Established-researcher-specific errors:**

1. Recycling text from other grants → fragmented, possibly outdated content
2. Safe, unimaginative, non-visionary research
3. Cronyism / nepotism in partner selection
4. Relying on reputation ("take the grant for granted")

## Diagnostic Workflow (for Reviewing a Draft)

When asked to review a draft against this skill:

1. **First-pass structural scan** — does the draft have Title, Acronym (if required), Abstract, Introduction, Research Plan with WPs, Relevance, Impact, Budget, CV/Host? Any section missing or out of order?
2. **Mindset check** — flag any "we might find…" / retrospective language that betrays article-thinking.
3. **Definite-form sweep** — find all conditional/hedged commitments and rewrite them (see Definite-Form Rule table).
4. **Assert-justify audit** — read first sentence of every paragraph; does it carry the key message?
5. **Aim-visibility check** — is the Aim stated in the first sentence of the Introduction? Repeated throughout? Echoed in the Abstract?
6. **SMART check on every Objective.**
7. **WP anatomy check** — does every WP have all 6 elements?
8. **PERT/Gantt realism** — no isolated WPs, no WP starting at the same time unless parallel by design, durations proportional to effort.
9. **Funder-mission alignment** — are the funder's exact keywords present? Is there a "relevance to the call" paragraph?
10. **Pitfall checklist** — walk through Common Pitfalls §; flag any matches.
11. **Budget justification depth** — does each line item explain WHAT, WHY, WHEN?
12. **Format / page-limit check** — what is the call's limit? Does the draft comply?
13. **Output the critique** — use the three-section structure from the academic-proofreading skill: (1) high-level methodology/logic critique with line refs, (2) structural/traceability issues with line refs, (3) grammar/style line-by-line.

## Common Pitfalls When Applying This Skill

- **Do not blindly apply "definite form" to truly uncertain scientific claims.** The rule applies to _commitments_ (we will do X, the plan will deliver Y) — not to scientific hypotheses. Hypotheses should still be framed as testable predictions. The rule is about proposal _logistics and intent_, not scientific hedging.
- **Do not strip all hedging from contingency sections.** The whole point of contingency is to acknowledge risk; the sentence-structure rule applies (positive clause at end), not the elimination of the risk acknowledgement.
- **Do not invent funder keywords.** Match what the actual call uses — hallucinated alignment destroys credibility.
- **Do not assume English.** Many German proposals (BMBF, DFG, AvH) require German; switch the skill's language examples accordingly if the user requests German output.
- **Do not over-format.** If the funder's template uses Arial 11 single-spaced, do not insert emojis, coloured boxes, or non-standard fonts even if "formatting tricks" tempt you.
- **Do not propose too much.** A common reviewer complaint is over-scoping. If a draft has 8 WPs and the call funds 36-month projects, flag the ambition.
- **Do not let the Abstract drift into the State-of-the-Art.** The abstract must zoom from aim → method → expected outcome; do not allocate abstract space to literature review.

## Verification Checklist

Before considering a draft "ready for submission":

- [ ] Aim stated in the first sentence of the Introduction AND in the first sentence of the Abstract
- [ ] Every Objective is SMART (S/M/A/R/T all checkable)
- [ ] Every WP has all 6 elements (Title, Objectives, Partners, Methods, Deliverables, Milestones)
- [ ] No conditional/hedged commitments in proposal logistics (we will / the project will / the host will…)
- [ ] Every paragraph follows assert-justify (first sentence carries the message)
- [ ] PERT chart drawn BEFORE Gantt; both colour-blind safe
- [ ] Funder's exact keywords present in Title, Abstract, Relevance section
- [ ] Each budget line justified (what + why + when)
- [ ] Contingency / Plan B sections present for high-risk components
- [ ] No bare cross-references to web pages or page numbers ("see page 11", "see www.…")
- [ ] Each work partner is essential, eligible, and has letter of commitment
- [ ] Title and Abstract are stand-alone understandable
- [ ] Format/font/page-limit strictly observed
- [ ] Title page / first page proofread thrice — it sets the tone
- [ ] Common Pitfalls § walked through; no matches unaddressed
