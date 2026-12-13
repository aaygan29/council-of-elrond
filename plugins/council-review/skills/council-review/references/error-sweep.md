# Error sweep - generate, then verify

The gate ladder asks whether the *design* supports the claim. The error sweep asks a
narrower, complementary question: **is there a concrete mistake in the work as
written?** A wrong number in a table, a sign error in a derivation, a citation that
does not exist, two sections that contradict each other. These are the errors that
trigger errata and retractions, and they are exactly where AI reviewers are weakest
(SPOT: best model 21.1% recall, 6.1% precision; arXiv:2505.11855).

The design follows what has measurably worked:

- **Google's Paper Assistant Tool (PAT)**, deployed pre-submission at STOC 2026 and
  ICML (arXiv:2606.28277), uses inference scaling on Gemini Deep Think: many
  candidate checks, then verification, rather than one pass. It reported a 34% recall
  gain over zero-shot on SPOT's math errors, and 11.6% of STOC respondents said it
  found significant errors that took over an hour to fix.
- **Google's AI co-scientist** reflection agent spends most of the system's compute
  on verification, including a *deep verification* review that decomposes a
  hypothesis into its assumptions and checks each one (arXiv:2502.18864).
- **FutureHouse's ContraCrow** (arXiv:2409.13740) searches for statements that
  contradict the literature; about 70% of its flagged contradictions were validated
  by experts. Useful, but 30% were not: candidates need verification.

- **Benchmarking Agentic Review Systems** (Nguyen et al., arXiv:2606.19749) compared
  open and commercial reviewers on injected errors. The best system reviewed the paper
  **passage by passage while carrying a running summary**, then consolidated. It
  reached 71.6% recall against 59.8% for a single zero-shot prompt with the same model.
  The gain was largest on prose-level reasoning errors (36.8% to 68.4%), and the union
  of several models reached 83.3%. In real use, most downvoted comments were false
  positives or nitpicks.

So the sweep has two phases with opposite goals. **Phase 1 maximizes recall**
(flag anything that might be wrong). **Phase 2 maximizes precision** (try to kill each
flag). Only survivors become findings.

Scope: run the full sweep in Deep; run passes S1, S2, and S4 in Standard; skip in
Quick unless the user points at a specific number.

---

## Phase 1 - Candidate generation (recall)

**For long papers, read passage by passage.** Walk the paper one section or roughly
one page at a time. Keep a running summary of definitions, notation, stated
assumptions, and every number claimed so far, and check each passage against it. A
single read of a 30-page paper misses the passages in the middle. Then make the lens
passes below over the whole paper.

Make several independent passes, each with one lens. Do not filter yet; write every
candidate down with its anchor.

**S1 - Number consistency.** Collect every quantitative statement and trace it across
the work: abstract vs. results text vs. tables vs. figure annotations vs. captions vs.
conclusion. Check: same N everywhere; percentages that match their counts; totals
that sum; degrees of freedom consistent with N and the stated test; CIs that contain
the point estimate; "improves by X%" matching the table's two numbers (relative vs.
absolute points). In artifact mode, trace each number to the file that produced it.

**S2 - Statistical arithmetic.** The hard-check battery in
`statistical-robustness.md` section E (statcheck p-recomputation, GRIM/GRIMMER,
SE/SD/CI coherence). Run what the reported numbers permit.

**S3 - Derivation and notation.** For each equation chain or proof: is each step
valid; do variables keep one meaning; do indices and dimensions agree; are
inequalities applied in the right direction and under their conditions; do edge cases
(n=0, empty set, division by a quantity that can be zero) break the step? Inconsistent
variable names and misapplied inequalities were among the most common real errors PAT
flagged at STOC.

**S4 - Citation existence and support.** For every reference the central claims lean
on (and in Deep scope, the whole bibliography): does the work exist, with these
authors, year, and venue? Does it say what the sentence attributes to it? Hallucinated
references reached accepted NeurIPS 2025 papers (about 100 confirmed across ~51 papers,
GPTZero, Jan 2026) and ICLR 2026 submissions; both venues treat them as grounds for
rejection or revocation. Use the reference-verification tool if one is available
(e.g., `verify_reference` / `verify_bibtex` against OpenAlex/arXiv), otherwise a
literature search. Never mark a citation fabricated on memory alone: "not found" in
one index is a candidate, not a verdict.

**S5 - Internal contradiction.** Statements in one section that conflict with
another: the method says 5-fold CV and the appendix says a single split; the abstract
says "all datasets" and Table 3 omits two; the limitations section concedes what the
introduction claims.

**S6 - Assumption decomposition (deep verification).** For each central claim, list
the assumptions it needs to be true (data, model, statistical, causal, domain). For
each, mark: stated and justified / stated but unjustified / unstated. An unstated
assumption that is false in the paper's own setting is a candidate error. This is the
same discipline as Gate T, extended to empirical claims.

**S7 - Contradiction with established results.** Claims that conflict with well
established findings in the field. A conflict is not an error; it is an
extraordinary claim that needs extraordinary evidence, and the paper must engage
with the conflicting result. Missing engagement is the candidate.

## Phase 2 - Verification (precision)

For each candidate, try to refute it before keeping it:

1. **Re-read in context.** Is the "inconsistency" explained by a footnote, a different
   subset, a stated rounding rule, a definition elsewhere, an appendix? Search the full
   text and supplement before concluding something is missing.
2. **Recompute independently.** For arithmetic and statistics, recompute from the
   reported inputs. Show the arithmetic. If the inputs are not reported, the candidate
   becomes `evidence-blocked`, not an error.
3. **Steelman.** What is the most charitable reading under which the authors are
   right? If it is plausible, downgrade to a clarity request.
4. **Folklore check.** Could the step rest on a standard result the authors did not
   write down? Tag `possible-folklore`; ask them to state or cite it.
5. **Severity.** Does the surviving error change a central claim (Blocker), weaken it
   (Major), or sit off the critical path (Minor / Nit)? A real typo in a non-central
   table is a Nit no matter how confidently it was found.

**Cap the nits.** False positives and nitpicks are what users downvote most. Report
at most a handful of Nits, grouped in one line, and never let them outnumber the
substantive findings.

Report survivors in the severity-ranked findings with the grounding tag `Recomputed`
or `Anchored`. Report killed candidates only in Deep scope, in one line each, so the
author can see what was checked. Add the sweep's scope to the Coverage statement.

## What the sweep is not

- Not a substitute for the gate ladder. A paper can be free of arithmetic errors and
  still fail Gate 4 on an uncontrolled confound.
- Not a style pass. Typos and grammar belong in one Nit line at most.
- Not an accusation. A wrong number is a finding about the work; whether it was an
  honest slip is not the Council's business, except where Guard 1 (injection) or a
  fabricated citation pattern makes integrity itself the finding.
