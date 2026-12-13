# Council of Elrond

An empirical, adversarial research-review tool (Claude Code skill) for any quantitative empirical claim. It convenes a fixed panel of skeptics and withholds a verdict until the work has survived a hard empirical gate ladder, so a weak finding can fail here, in private, rather than in front of a reviewer or after publication.

It is domain-tuned for in-silico neuroscience / neuro-AI, but the gate ladder is general: any paper, proposal, preregistration, results file, or code artifact that makes a quantitative claim can be reviewed with it, and it maps onto clinical/biomedical reporting standards (CONSORT, STROBE, PRISMA, ARRIVE).

## Install

Requires [Claude Code](https://code.claude.com). Add this repo as a plugin marketplace, then install the plugin:

```bash
claude plugin marketplace add aaygan29/council-of-elrond
```

```bash
claude plugin install council-review@council-review
```

Then invoke it in any Claude Code session, either by slash command or in plain language:

```
/council-review review my paper at ./draft.md before I submit to NeurIPS
```

It also triggers automatically on requests like *"is this finding real?"*, *"would this survive more seeds?"*, *"am I overclaiming?"*, *"tear this apart"*, or *"review my results"* — pointed at a manuscript, a results file, or a code+results directory.

See [`examples/example-review.md`](examples/example-review.md) for a full sample review on a fictional manuscript.

## What it does

- Works on two kinds of input:
  - **Documents / write-ups** (Markdown, PDF, DOCX): drafts, proposals, preregistrations.
  - **Live artifacts** (code, results files, notebooks, statistical output): recomputes headline numbers from the source files instead of trusting the prose. A number in the text that disagrees with its source file is flagged. Reading and recomputing from static outputs is automatic; actually *running* your code (e.g. re-executing a script via `verification-loop` in a Deep review) is opt-in, done only when you ask or after it confirms, since that can have side effects.
- Runs a twelve-seat skeptic panel (eight standing + four specialists) and an extended gate ladder. The empirical core (Gates 0-6) asks whether the finding is real: provenance/leakage, seed variance, specification robustness, specificity, confound control, mechanism/necessity, claim calibration. The methodology-completeness tier (Gates 7-11) asks whether the study was well built and reported: external validity/generalization, measurement validity and reliability, reproducibility/computational provenance, ethics/safety/responsible disclosure, and analytic integrity (preregistration, confirmatory-vs-exploratory). Each seat maps to a distinct pillar of experimental methodology, so the panel covers a study end to end.
- **Quantitative error analysis.** For every headline number it does the arithmetic a hostile methods reviewer would: which error is at risk here (Type I false positive vs Type II underpowered null), the multiple-comparisons expectation and binomial by-chance tail, survivors after correction, minimum detectable effect size, positive predictive value at the true prior, statcheck/GRIM consistency, p-curve/caliper p-hacking screens, and leave-one-out fragility. Adjectives are not allowed to stand in for the computed bound. See `statistical-robustness.md`.
- **Conditional multiverse robustness (Gate M).** For in-silico neuro/AI work (and only there), it extends specification robustness from a few spot-checked alternatives to a systematically enumerated analytical multiverse - preprocessing, parcellation/ROI, embedding/checkpoint, alignment metric, correction - and reports the fraction of that space in which the effect survives. Non neuro/AI work marks it N/A.
- **Conditional figure review (Gate F).** When (and only when) the work contains figures, it judges each one on message/takeaway, honesty of the visual encoding (truncated axes, missing error bars, absent chance line), readability/colorblind-safety, and claim-figure correspondence. A figure that quietly contradicts a central claim is a Blocker. Text-only drafts skip it. See `figure-review.md`.
- **Optional NeurIPS-style score (Gate S).** When a NeurIPS-style venue is named or a rating is requested, Elrond translates the verdict onto the five-axis reviewer form - Soundness /4, Presentation /4, Contribution /4, Overall /10, Confidence /5. Every axis cites a gate result or a named finding, the Overall sits inside the verdict's band (REJECT 1-4, MAJOR REVISION 4-6, ACCEPT 6-9), and the score never overrides the ACCEPT/MAJOR REVISION/REJECT decision. See `neurips-scoring.md`.
- **Every gate has a reviewer.** Each gate is owned by a named Council seat accountable for that failure mode, so no failure mode is anyone's spare-time job. The full roster is in [The Council](#the-council) below.
- **Two stances.** A *gatekeeper* stance for pre-submission ("tear it apart") and a *development* stance that keeps the rigor but adds generative paper-writing feedback: an exposition/argument-chain pass, generative figure feedback, and a Reviewer-2 pre-mortem that pre-loads the objections a hostile reviewer will raise. See `paper-development.md`.
- Returns a decision (ACCEPT, MAJOR REVISION, or REJECT), a severity-ranked list of findings, and the single highest-leverage change that would move the work up one level.
- **Self-calibrates.** Every finding carries an explicit confidence and abstains (rather than guessing a severity) when the artifact is evidence-blocked; the Council runs a self-guard against its own reviewer biases (anchoring, halo, confirmation, severity inflation); the single load-bearing finding behind a REJECT/MAJOR REVISION is verified before it's allowed to drive the verdict; and a final coherence pass reconciles the gate ladder, Claim Ledger, Council objections, and verdict before output.
- **Scales to the ask.** Quick / Standard / Deep review scopes trade breadth and orchestration for speed without relaxing empirical rigor, and a conditional Gate T (theoretical soundness) fires for formal/mathematical claims.
- **Portable beyond in-silico neuro/AI.** The gate ladder maps onto reporting standards - CONSORT, STROBE, PRISMA, ARRIVE, clinical-trial hooks, and the ML-specific REFORMS, TRIPOD+AI, CONSORT-AI/SPIRIT-AI, DOME, CLAIM, and the NeurIPS/ICML checklists - via `references/domain-adaptation.md`, so clinical, biomedical, observational, and ML-based science can be reviewed with the same ladder.
- **Guards against the measured failures of AI reviewers.** The Council is itself an AI reviewer, so it is held to what the field has measured about AI review (see `review-integrity.md`): an injection scan that treats the manuscript as data and reports hidden reviewer-directed text as an integrity Blocker; leniency and rating-compression countermeasures (base-rate anchoring and a "weaker twin" discrimination check); a strip test so polished prose cannot buy a better verdict; sealed seat notes and a minority report against herding; anchored findings with grounding tags and a transplant test against generic comments; a coverage statement instead of "no errors found"; and a one-line confidentiality note when refereeing someone else's submission.
- **Generate-then-verify error sweep.** Separate from the design gates, a two-phase hunt for concrete mistakes (number consistency across abstract/tables/figures, statistical arithmetic, derivation and notation errors, citation existence and support, internal contradictions, unstated assumptions): candidates generated for recall, then each one attacked for precision before it becomes a finding. See `error-sweep.md`.
- **Gate A: automated-research audit.** When an AI system ran the experiments or wrote the paper, it demands the denominator of attempts, agent logs and code, a human-fixed benchmark and metric, and statement-level traceability, because post-hoc selection by an agent is invisible in the manuscript.
- **Built to be acted on.** A two-sentence TL;DR under the verdict, a one-screen Quick format, a revision plan ordered by verdict leverage per unit of effort (development stance), and an optional JSON export for tracking findings across drafts or in CI.

## Beyond the first review: the whole review cycle

Studies of what researchers want from AI review point the same way. The top use is a pre-submission self-check, the most requested format is a claim-level map of gaps with fixes, and authors want the review clearly labeled and fitted to the venue (EMBO Reports 2026; Leblanc & Picek, arXiv:2605.16623). The 2026 survey of AI peer review (arXiv:2604.27924) names rebuttal, meta-review, and revision as the stages with the least tool support, and no current AI review tool covers grant review. The Council now runs all of these on the same gates, seats, and guards:

| Workflow | What it does | Reference |
|---|---|---|
| Review (gatekeeper or development) | Verdict, grounded findings, the one experiment that would change it; claim-tree view for drafts | `SKILL.md`, `paper-development.md` |
| Rebuttal | Splits the reviews into points and classifies each one (misreading, fixable, needs work, structural, rebuttable with evidence). Drafts responses grounded in the paper, with an author checkpoint before anything is promised | `review-workflows.md` W1 |
| Meta-review / review audit | Area-chair synthesis that weighs reviews by evidence rather than score; or audits a single review for grounding, correctness, specificity, and calibration | `review-workflows.md` W2 |
| Re-review | Marks each earlier finding resolved, partly resolved, or unresolved; checks edited regions for regressions; flags claims that grew stronger without new evidence | `review-workflows.md` W3 |
| Grant review | Scores on the funder's own rubric (NIH simplified framework, NSF, ERC, Horizon Europe, fellowships), adds a study-section pre-mortem, and catches proposal-specific failures (fishing aims, a domino plan, power never justified) | `grant-review.md` |

Every review is labeled as AI-generated and sets its bar from the genre (workshop, conference, journal, registered report, proposal), so a workshop paper is not judged as a journal article. Long papers are read passage by passage with a running summary, the design that raised injected-error recall from 59.8% to 71.6% in the 2026 agentic-review benchmark (arXiv:2606.19749). Photographic figures get an image-integrity screen, and every work the review itself cites is verified.

## The Council

A lone reviewer has blind spots: they wave through an overclaim because the method is elegant, or forget to check confounds when the stats look clean. The Council fixes this by making each failure mode *someone's* named responsibility. Every gate is ruled by one seat who is relentless about that one thing, so a study is covered end to end and nothing falls through the gaps between reviewers.

**Standing panel** (sits on every review):

| Seat | Rules over | Why that gate matters |
|---|---|---|
| **Elrond** — Convener & Statistician | **Gate T** (theoretical soundness) · **Gate S** (venue scoring) · verdict synthesis | Aggregates every seat's objection into the ACCEPT/MAJOR REVISION/REJECT decision, checks the statistics under it, validates any formal/mathematical claim, and — when a venue is named — translates the verdict onto the NeurIPS five-axis score. A wrong synthesis or an ungrounded score is the review's own failure. |
| **Gandalf** — Replication Skeptic | **Gate 1** (variance) · **Gate 2** (specification robustness) · **Gate M** (multiverse, neuro/AI only) | The most common way a finding is fake: a dramatic single run that is really seed variance, or a result that lives at exactly one hyperparameter. If it does not survive twenty seeds and a sweep of reasonable choices, it is noise in a costume. For in-silico neuro/AI work he escalates Gate 2 to a full analytical multiverse (Gate M). |
| **Aragorn** — Provenance Auditor | **Gate 0** (provenance, leakage, baselines) | If the ground is not real, nothing above it can be. Synthetic data read as biology, test-set leakage, or a score with no chance baseline makes every downstream gate moot — which is why Gate 0 is terminal. |
| **Galadriel** — Construct & Measurement Validity | **Gate 4** (confounds) · **Gate 8** (measurement validity & reliability) | A metric that measures a convenient proxy instead of the named construct, or an effect that is really an effect of size/length/frequency, produces a "result" about the wrong thing. If the instrument is unreliable, the effect may be noise it lets through. |
| **Boromir** — Overclaim Sentinel | **Gate 6** (claim calibration) | The gap between what was shown and what is said is where papers die in review. "Causes/drives/enables" needs intervention, not correlation; in-silico is not in-vivo. Language must never exceed the evidence tier. |
| **Gimli** — Single-Instrument Devil's Advocate | **Gate 3** (specificity) · **Gate 5** (mechanism / necessity) | Strip away the favorite model, dataset, or metric: does the finding stand? Is the *named* mechanism specifically responsible, or would any generic alternative do as well — and does it actually carry the functional load, or is it present-but-redundant under ablation? |
| **Legolas** — Literature Anchor | novelty & citation integrity (feeds the Contribution axis of Gate S) | A rediscovery dressed as a first, or citations that do not say what they are claimed to say, sinks a contribution regardless of how sound the method is. Legolas checks prior art by actually searching, not asserting from memory. |
| **Samwise** — Figure & Exposition Auditor | **Gate F** (figure integrity, fires only when figures are present) | Figures are where encoding quietly lies — truncated axes, missing error bars, a hand-picked example narrated as typical. A figure that contradicts a central claim is a Blocker. On text-only work he runs the exposition/argument-chain pass instead. |

**Specialist seats** (convene when the design invites them):

| Seat | Rules over | Why that gate matters |
|---|---|---|
| **Faramir** — External Validity | **Gate 7** (generalization, boundary conditions) | "Generalizes" claimed from one dataset/model/site, or a convenience sample the claim silently outgrows, breaks the moment it meets the far shore. Faramir demands the OOD or transfer test behind a general claim. |
| **Eowyn** — Reproducibility & Open Science | **Gate 9** (reproducibility, computational provenance) | A result no independent party can re-run is a rumor. Seeds, configs, exact splits, code, environment, and compute must be released so "better" is separable from "bigger budget." |
| **Bilbo** — Preregistration & Analytic Integrity | **Gate 11** (confirmatory vs exploratory, HARKing, forking paths) | An exploratory finding narrated as an a priori prediction is a false confirmatory claim. Bilbo checks whether the analysis was specified before the data spoke, or the map was drawn after the treasure was found. |
| **Treebeard** — Ethics, Safety & Responsible Disclosure | **Gate 10** (ethics, safety, dual-use, broader impact, fairness) | Consent/IRB gaps, unaddressed licensing/PII, or a misuse-capable capability released without a disclosure thought can be terminal on their own, independent of technical quality — a sound method done irresponsibly is still a reject. |

Full seat charge sheets — each seat's questions, tells, and signature line — are in [`references/council-seats.md`](plugins/council-review/skills/council-review/references/council-seats.md).

## Research grounding

The v0.4 and v0.5 additions are drawn from the AI-for-science and AI-review literature rather than intuition:

| Source | What it showed | What the Council does with it |
|---|---|---|
| Google Research, Paper Assistant Tool at STOC 2026 and ICML ([blog](https://research.google/blog/gemini-provides-automated-feedback-for-theoretical-computer-scientists-at-stoc-2026/), [arXiv:2606.28277](https://arxiv.org/abs/2606.28277)) | Inference-scaled checking found real proof and calculation errors (11.6% of STOC respondents: significant errors needing over an hour to fix) but only 55.8% judged feedback well grounded; folklore results caused false flags | Generate-then-verify sweep, grounding tags, `possible-folklore` tag |
| Google AI co-scientist ([arXiv:2502.18864](https://arxiv.org/abs/2502.18864)) | Most compute goes to verification; deep verification decomposes a hypothesis into assumptions | Assumption decomposition (sweep S6), proposal/hypothesis track |
| SPOT benchmark ([arXiv:2505.11855](https://arxiv.org/abs/2505.11855)) | No model exceeded 21.1% recall / 6.1% precision on real errata-level errors | Coverage statement; never "no errors" without scope |
| Luo, Kasirzadeh & Shah, hidden pitfalls of AI scientist systems ([arXiv:2509.08713](https://arxiv.org/abs/2509.08713)) | Benchmark selection, leakage, metric misuse, post-hoc selection; detection improves sharply with logs and code | Gate A |
| Kosmos / Edison Scientific ([arXiv:2511.02824](https://arxiv.org/abs/2511.02824)); Agents4Science 2025 ([arXiv:2511.15534](https://arxiv.org/abs/2511.15534)) | Statement-to-code traceability works; interpretation statements are least accurate; AI papers carried hallucinated references | Statement-level traceability in Gate A; extra scrutiny of interpretation claims |
| FutureHouse PaperQA2 / ContraCrow ([arXiv:2409.13740](https://arxiv.org/abs/2409.13740)) | Literature-contradiction flags were ~70% expert-validated | Contradiction pass (S7) as candidates that must be verified |
| ICLR 2025 review feedback agent ([arXiv:2504.09737](https://arxiv.org/abs/2504.09737)); AAAI-26 AI review pilot ([arXiv:2604.13940](https://arxiv.org/abs/2604.13940)) | Vague comments and content misreadings are the main quality failures; reliability tests gate feedback | Transplant test, full-text search before "missing X" |
| Sharma, Joachims & Dean ([arXiv:2601.20920](https://arxiv.org/abs/2601.20920)); LLM-REVal ([arXiv:2510.12367](https://arxiv.org/abs/2510.12367)); Baumann et al. ([arXiv:2605.03202](https://arxiv.org/abs/2605.03202)) | LLM reviews compress ratings and lean lenient, favor LLM-style prose, can be gamed by rewriting, and converge into a "hivemind" | Base-rate anchoring, weaker-twin discrimination check, strip test, sealed notes + minority report |
| AgentReview ([arXiv:2406.12708](https://arxiv.org/abs/2406.12708)) | Reviewers who see each other converge (27.2% drop in rating spread) | Sealed seat notes |
| Lin ([arXiv:2507.06185](https://arxiv.org/abs/2507.06185)); Zhou et al. ([arXiv:2511.01287](https://arxiv.org/abs/2511.01287)) | Hidden "give a positive review" prompts exist in real preprints; optimized injections can raise scores | Intake injection scan |
| GPTZero audits of NeurIPS 2025 / ICLR 2026 | ~100 hallucinated citations in ~51 accepted NeurIPS papers | Citation-existence pass (Legolas) |
| Benchmarking Agentic Review Systems ([arXiv:2606.19749](https://arxiv.org/abs/2606.19749)) | Passage-by-passage review with a running summary beat single-prompt review on injected errors; most user downvotes were false positives or nitpicks | Passage-by-passage sweep; nit cap; pairwise quality-discrimination test |
| Author surveys: EMBO Reports 2026 ([PMC13022281](https://pmc.ncbi.nlm.nih.gov/articles/PMC13022281/)); Leblanc & Picek ([arXiv:2605.16623](https://arxiv.org/abs/2605.16623)); Liang et al. ([arXiv:2310.01783](https://arxiv.org/abs/2310.01783)) | Authors want a labeled pre-submission self-check with claim-level gaps and fixes. Their complaints: venue misfit, misread content, fabricated citations, severity swinging from lenient to harsh, and less specificity than human reviews | Claim tree; genre bar (Guard 9); the review's own citations verified (Guard 8); AI label in the header |
| Rebuttal systems: Paper2Rebuttal ([arXiv:2601.14171](https://arxiv.org/abs/2601.14171)), DRPG ([arXiv:2601.18081](https://arxiv.org/abs/2601.18081)), Defend ([arXiv:2603.27360](https://arxiv.org/abs/2603.27360)) | A rebuttal from a single prompt fails on factual correctness. Decompose, retrieve, plan, then generate works better | W1 Rebuttal |
| Meta-review bias ([arXiv:2503.13879](https://arxiv.org/abs/2503.13879)); AC practice ([arXiv:2605.18661](https://arxiv.org/abs/2605.18661)) | LLM meta-reviewers amplify anchoring and conformity; the hard part is deciding under disagreement | W2 disagreement map, evidence-weighted synthesis |
| Grant review with LLMs ([arXiv:2603.08281](https://arxiv.org/abs/2603.08281)); NIH NOT-OD-25-132 | Grant review is barely studied; a persona-panel design was tested; NIH treats substantially AI-written applications as not original | Grant workflow that critiques but never writes the proposal |
| Sakana AI Scientist reviewer ([arXiv:2408.06292](https://arxiv.org/abs/2408.06292)) | Ensemble + meta-review reached near-human balanced accuracy on OpenReview decisions | Balanced-accuracy protocol for measuring the Council; sealed-subagent ensemble in Deep scope |
| REFORMS ([Sci. Adv. 2024](https://reforms.cs.princeton.edu/)) and Kapoor & Narayanan leakage taxonomy | Leakage is pervasive in ML-based science and erased claimed ML advantages when corrected | Domain mapping; Gate 0 leakage tells |

`references/review-integrity.md` also describes how to measure the Council itself (balanced accuracy on known decisions, seeded-error recall, rating discrimination, gameability, injection robustness), and `evals/evals.json` includes cases for each new guard, including a clean study that the Council must ACCEPT. All 17 evals were run blind on a separate model and graded against their expected behavior. Two runs stated a wrong number under the `Recomputed` tag (a binomial SE off by sqrt(10), an exact Spearman p of .058 where the true value is .033), so recomputed numbers must now come from a code tool when one is available.

## Data & grounding

The gate ladder encodes empirical failure modes that have sunk real in-silico studies: single-run "improvements" that were seed variance, cross-system correlations that were scale-confounded, components that were functionally redundant under ablation, and synthetic-data pilots that "fingerprinted" random seeds rather than biology. No external dataset is required; it operates on whatever artifact you give it.

## License

MIT - see [LICENSE](LICENSE).
