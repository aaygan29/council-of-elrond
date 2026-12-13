# Grant and fellowship proposal review

A proposal has no results to recompute. It is a claim about the future: this question
matters, this plan can answer it, and this team can carry it out. The Council judges
those three claims. The empirical gates become **design checks**: will the planned
work be able to pass each gate when it is done?

**Evidence base.** Grant review is the least-studied use of LLM review. Thorne et al.
(arXiv:2603.08281) tested LLM review of real EPSRC proposals with injected defects,
comparing single-pass review, section-by-section review, and a "Council of Personas"
panel. They note no earlier work had evaluated LLMs on grant review systematically. The
feature map of current AI review tools found none that does grant review. Two cautions
follow. LLM-assisted proposals were more similar to projects already funded
(PNAS 2026, NSF/NIH data), so AI help can make proposals less original. And NIH states
that applications substantially developed by AI are not the applicant's original work
(NOT-OD-25-132). The Council critiques; the applicant writes.

## 1. Load the funder's rubric

Use the funder's own criteria and scale, not a generic one. Ask which funder and
mechanism if it is not stated, and check the current call text, because rubrics change.

| Funder | Criteria (as of the rubric versions known to this skill) | Scale |
|---|---|---|
| NIH (simplified framework, 2025+) | **Factor 1** Importance of the research (significance, innovation); **Factor 2** Rigor and feasibility (approach); **Factor 3** Expertise and resources (investigators, environment), rated sufficient or gaps identified, not scored; plus Overall Impact and additional criteria (human subjects, vertebrate animals, biohazards, resource sharing) | 1-9, where 1 is best |
| NSF | **Intellectual Merit** and **Broader Impacts**, each judged on: potential to advance knowledge or benefit society; creative and original ideas; a well-reasoned, organized plan with a way to assess success; qualified team; adequate resources | Excellent to Poor |
| ERC | Scientific excellence as the sole criterion: the ground-breaking nature, ambition, and feasibility of the project, and the PI's intellectual capacity and creativity | per call |
| Horizon Europe | Excellence; Impact; Quality and efficiency of implementation | 0-5 per criterion, with thresholds |
| Fellowships (NRSA F-series, NSF GRFP, and similar) | Candidate potential and training plan weigh as much as the project; for GRFP, Intellectual Merit and Broader Impacts of the applicant and the plan | per program |

## 2. Map the Council onto the rubric

| Rubric question | Seats and checks |
|---|---|
| Is the question important and new? | **Legolas**: closest-prior-art delta (what exactly is new after the 1-3 nearest works?); is the gap real or manufactured? |
| Is the hypothesis sharp? | **Boromir** and **Elrond**: is it falsifiable, with a stated result that would refute it? Are the aims independent, so that Aim 2 survives if Aim 1 fails? |
| Will the approach produce interpretable results? | **Gandalf** (power and sample size justified with an effect size from a cited source, replication built in), **Galadriel** (validated measures; confounds and the plan to control them), **Gimli** (the control or ablation that would show specificity), **Bilbo** (prespecified primary outcomes; a registration plan where the field expects one) |
| Is it feasible? | Preliminary data at the right tier (pilot results as T1-T3, and not narrated as T4). Timeline against effort, the riskiest dependency named, and alternatives if it fails. Access to data, samples, or compute confirmed |
| Rigor and reproducibility (NIH-style) | **Aragorn** (the scientific premise: how strong is the prior evidence the proposal builds on?), biological variables such as sex considered, authentication of key resources, **Eowyn** (data and code sharing plan) |
| Broader impacts and ethics | **Treebeard**: human subjects, animals, dual-use, data management; are broader impacts concrete (who, what, how measured) or boilerplate? |
| Can this team do it? | Expertise matched aim by aim; named collaborators with letters for skills the team lacks |

Run the error sweep on the preliminary data and on the citations. Fabricated or
misattributed references in a proposal are as damaging as in a paper.

## 3. Proposal-specific failure tells

- **The fishing expedition**: aims described as "characterize" or "explore" with no
  hypothesis and no decision rule.
- **The domino plan**: every later aim depends on Aim 1 working.
- **Underpowered by design**: sample size chosen by budget, with no power analysis, or
  powered on an inflated pilot effect.
- **Pilot data narrated as proof**: an N=3 pilot described as "demonstrating" the
  effect (a Gate 6 overclaim in a proposal).
- **No pitfalls section**: no alternative approaches for the most likely failure.
- **Boilerplate impacts**: broader impacts that would fit any proposal (Guard 5's
  transplant test applies).
- **Scope against budget**: five years of work in a two-year mechanism.

## 4. Output

Use the standard review format, with these changes:
- Replace the venue score block with the **funder's rubric scores**, each tied to a
  named finding, plus an overall score on the funder's scale.
- Replace "What would change the verdict" with **the one revision most likely to move
  the score** (often: sharpen the central hypothesis, add a power analysis, or remove
  the dependency between aims).
- Add a **study-section pre-mortem**: the three critiques a panel is most likely to
  write in its summary statement, each marked defensible now, fixable, or structural.
- The verdict reads **Competitive / Needs revision / Not competitive** for the stated
  mechanism, not ACCEPT/REJECT.
