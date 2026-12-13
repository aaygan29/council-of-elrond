# Review workflows beyond the first review

A paper gets reviewed once, but the review process has more stages than that. After
the reviews come in, authors write rebuttals. Area chairs reconcile disagreeing
reviews. Revised drafts need re-checking against the earlier objections. The 2026
survey of AI peer review (arXiv:2604.27924) names rebuttal, meta-review, and revision
as the stages with the least tool support. Its feature map found no tool that tracks
whether a revision resolved earlier comments. This file gives the Council a workflow
for each stage. All of them reuse the gate ladder, the seats, and the integrity
guards. Only the input and the product change.

| Workflow | Input | Product |
|---|---|---|
| **W1 Rebuttal** | the paper + reviews it received | point-by-point response plan and draft, grounded in the paper |
| **W2 Meta-review / review audit** | the paper + several reviews (or one review to audit) | an area-chair synthesis, or a quality audit of a review |
| **W3 Re-review** | a previous Council review (or venue reviews) + the revised draft | finding-by-finding resolution status, regressions, claim drift |

---

## W1 - Rebuttal (author response)

**Evidence.** Directly prompting an LLM for a rebuttal does poorly on factual
correctness and on targeted refutation (Defend, arXiv:2603.27360). The systems that
work decompose the reviews, retrieve evidence from the paper, plan, and only then
write. They also verify each claim before it goes into the draft (Paper2Rebuttal,
arXiv:2601.14171; DRPG, arXiv:2601.18081). The author stays in control at
checkpoints.

**Procedure.**
1. **Decompose.** Split every review into atomic points: one concern each, with the
   reviewer ID and a short quote. Merge duplicates across reviewers, but keep who
   raised what.
2. **Classify each point** (honestly; this is where the Council's adversarial
   training pays off for the author):
   - `misreading`: the paper already answers it. Give the section, line, or table.
   - `valid-fixable-now`: true, and fixable with wording, an added analysis on data
     in hand, or a clarification.
   - `valid-needs-work`: true, and needs new runs, more seeds, or a new baseline. Say
     whether it fits in the rebuttal window.
   - `valid-structural`: true, and only scoping the claim down answers it.
   - `disagree-with-evidence`: the reviewer is wrong, and evidence exists to show it
     (a citation, a number, a control).
   - `out-of-scope`: a fair request that a reasonable venue would not require.
3. **Run the gate the point belongs to.** A "would this survive more seeds?" point is
   a Gate 1 question. Answer it the way Gandalf would, not the way the author hopes.
   If the reviewer is right, the rebuttal says so.
4. **Retrieve before writing.** Every factual statement in the response points at
   evidence: a paper location, a recomputed number, a new result the author has
   actually produced, or a verified citation. Never promise an experiment the author
   has not agreed to run. Never cite a result that does not exist yet.
5. **Plan by leverage.** Order the responses by which point most likely drives each
   reviewer's score. Lead with the concession or new result that moves the most
   decisive reviewer.
6. **Draft.** One block per point: short, with no thanks or apologies. Restate the concern in one
   line, give the answer with the evidence, and say what changed in the paper
   ("added to Sec 4.2, Table 5"). Keep the tone factual. Never argue with the
   reviewer's competence.
7. **Checkpoint.** Before drafting, show the author the classification table and the
   list of promised changes. The author decides what to promise.

**Output.**
```
## Rebuttal plan
| # | Reviewer | Point (quote) | Class | Evidence / action | Effort | Score leverage |
## Draft responses   (per reviewer, per point, evidence-anchored)
## Changes promised in the paper   (each one must be done before camera-ready)
## Points we concede
```

**Guardrails.** Never fabricate a number, a citation, or a completed experiment. A
`misreading` claim must quote the exact passage. If the honest classification is
`valid-structural`, say so to the author. A rebuttal that defends an overclaim burns
credibility the paper needs for its other points.

## W2 - Meta-review and review audit

**Evidence.** LLM meta-reviewers inherit and amplify human biases such as anchoring
and conformity (arXiv:2503.13879). Area chairs say the hard part is deciding under
disagreement, not summarizing (arXiv:2605.18661, and interviews in Arous et al.,
AIES). Weighting opinions by support and review quality works better than averaging.
Reviews themselves contain recurring, classifiable errors; ReviewCritique catalogs
23 types.

**Meta-review procedure (area-chair mode).**
1. Read the paper yourself first and run at least the core gates 0-6. A meta-review
   that never read the paper is a summary of opinions.
2. Extract each review's claims about the paper. Mark each claim **supported**
   (the paper, or the Council's own check, confirms it), **refuted** (it is a
   misreading), or **unresolved**.
3. Build a **disagreement map**: where reviewers disagree, name the factual question
   underneath ("is the baseline tuned?") and settle it from the paper wherever you
   can.
4. **Weigh by evidence, not by count or confidence.** One specific, verified Blocker
   outweighs three vague accepts. A high-confidence review built on a misreading
   carries little weight. Do not anchor on the first review or the highest score
   (Guard 4 applies to the reviews too).
5. Recommend a decision with the one or two factors that decide it. Name what the
   rebuttal would need to show to change it.

**Review-audit procedure** (a reviewer checking their own draft review, or an author
or AC judging a received one). Score each comment on:
- **Grounded**: does it point at a specific place in the paper?
- **Correct**: does the paper actually have this problem, after searching the full
  text and appendix?
- **Specific**: does it pass the transplant test (Guard 5)?
- **Actionable**: could the authors act on it?
- **Calibrated**: does its severity match its effect on the central claims?
- **Professional**: does it criticize the work, not the authors?

Then check the review as a whole. Does the score follow from the comments? Did the
reviewer miss a gate failure the Council found? Is the review mostly summary? This is
the job the ICLR 2025 feedback agent did at scale (arXiv:2504.09737). 27% of reviewers who got
that feedback updated their reviews.

## W3 - Re-review (revision tracking)

**Why.** "Did they fix what we asked?" is the most common second-round question, and
no reviewed tool tracks it (ARIES and CASIMIR link comments to edits in research
settings only). A re-review that starts from scratch also wastes the first round. It
can contradict itself, raise new nits, or miss a claim that quietly grew.

**Procedure.**
1. Load the previous findings. Use the Council's JSON export when it exists; otherwise
   extract them from the earlier review or from the venue reviews.
2. For each finding, locate the change in the new draft and mark it **resolved**
   (quote the fix), **partially resolved** (say what is still missing), **unresolved**,
   or **resolved by scoping** (the claim was narrowed instead of supported; this is a
   legitimate fix and counts as resolved).
3. **Regression sweep.** Re-run the gates the edits touched. New analyses bring new
   ways to fail: a new seed sweep can show a smaller effect, and a new baseline can
   be untuned.
4. **Claim drift.** Compare the central claims across versions. A claim that got
   *stronger* without new evidence is a Gate 6 finding, even if every old comment was
   addressed.
5. **No new nits from the same reviewer** unless they bear on a central claim. A
   second round is for closing issues, not opening fresh minor ones.
6. Re-render the verdict and say which resolved findings moved it.

**Output.**
```
## Resolution table
| Finding | Previous severity | Status | Evidence (new draft location) |
## Regressions and new issues   (from edited regions only)
## Claim drift   (v1 wording -> v2 wording -> supported?)
## Updated verdict   (and which resolutions moved it)
```
