---
id: ct:tallying-heuristic
type: Heuristic
title: Tallying heuristic
aliases: [tallying, equal-weight rule, unit-weight model, Dawes' rule]
domain: heuristics-and-dual-process
summary: >-
  A fast-and-frugal rule that skips estimating how much each cue matters: it
  counts (or adds with equal weights) the cues that favour each option and
  chooses the option with the higher total.
level: intermediate
evidenceStatus: mixed
broader: [ct:fast-and-frugal-heuristics, ct:heuristic]
related: [ct:take-the-best, ct:weighted-additive-rule, ct:overfitting, ct:ecological-rationality, ct:recognition-heuristic, ct:bounded-rationality]
requires: [ct:fast-and-frugal-heuristics]
relations:
  - {predicate: introducedIn, object: ct:the-robust-beauty-of-improper-linear-models, source: s1, confidence: high}
  - {predicate: introducedBy, object: ct:robyn-dawes, source: s2, confidence: medium}
  - {predicate: contrastsWith, object: ct:take-the-best, source: s2, confidence: high}
  - {predicate: contrastsWith, object: ct:weighted-additive-rule, source: s1, confidence: high}
  - {predicate: explainedBy, object: ct:ecological-rationality, source: s2, confidence: high}
  - {predicate: studiedIn, object: ct:judgment-and-decision-making, source: s3, confidence: high}
sameAs: []
sources:
  - id: s1
    title: "The robust beauty of improper linear models in decision making"
    publisher: American Psychologist 34(7), 571-582 (Dawes, 1979), copy at Carnegie Mellon University
    url: https://www.cmu.edu/dietrich/sds/docs/dawes/the-robust-beauty-of-improper-linear-models-in-decision-making.pdf
    type: primary
    accessed: 2026-12-09
  - id: s2
    title: "Homo heuristicus: Less-is-more effects in adaptive cognition"
    publisher: Malaysian Journal of Medical Sciences 19(4), 6-16 (Brighton & Gigerenzer, 2012), PubMed Central
    url: https://pmc.ncbi.nlm.nih.gov/articles/PMC3629675
    type: peer-reviewed
    accessed: 2026-12-09
  - id: s3
    title: "Fast or frugal, but not both: Decision heuristics under time pressure"
    publisher: Journal of Experimental Psychology - Learning, Memory, and Cognition (Bobadilla-Suarez & Love, 2017), author's copy at UCL Discovery
    url: https://discovery-pp.ucl.ac.uk/10038268/1/2017-23585-001.pdf
    type: peer-reviewed
    accessed: 2026-12-09
  - id: s4
    title: "On the suitability of fast and frugal heuristics for designing values clarification methods in patient decision aids: a critical analysis"
    publisher: Health Expectations 16(3), e73-e79 (Pieterse & de Vries, 2013), PubMed Central
    url: https://pmc.ncbi.nlm.nih.gov/articles/PMC5060669
    type: peer-reviewed
    accessed: 2026-12-09
created: 2026-12-09
---

# Tallying heuristic

Tallying is a rule for judging which option scores higher on some criterion without working out how important each piece of evidence is. You list the relevant cues, count how many favour each option (or add standardised scores with equal weights), and pick the option with the larger total.[^s2] Unlike take-the-best, which decides on the single most valid cue that discriminates, tallying is *compensatory*: a weakness on one cue can be offset by strengths on others, but every cue counts the same.[^s2][^s3]

## Origin

The idea grew out of 1970s research on "improper" linear models, whose weights are set by some non-optimal method such as equal weights, intuition or chance.[^s1] Robyn Dawes's 1979 *American Psychologist* paper, "The robust beauty of improper linear models in decision making", gathered the evidence that equal-weight composites predict nearly as well as, and sometimes better than, regression weights fitted to data.[^s1] Brighton and Gigerenzer recount that when Dawes first presented such results, senior colleagues called them impossible.[^s2] The fast-and-frugal heuristics program later adopted equal weighting as "tallying", one of the tools in its adaptive toolbox.[^s2]

## How it works

The procedure has three steps: choose cues that plausibly relate to the criterion, code each so that a higher value points toward a better outcome, and add them without weights.[^s1][^s2] Dawes stressed that the skill lies in the first two steps; in a phrase he borrowed from an earlier paper, the trick is knowing which variables to look at and then knowing how to add.[^s1]

Workplace example: a hiring panel screens two applicants for an analyst role on five cues agreed in advance: relevant degree, prior analytics work, a passed skills test, a strong work-sample, and good references. Applicant A meets four of the five; applicant B meets three but is far stronger on the skills test. Tallying ranks A first, because no cue is allowed to count more than another. A weighted scoring sheet might let B's test score dominate; take-the-best would stop at whichever cue the panel ranks highest.[^s2][^s1]

## Evidence

Dawes's comparisons are the classic data. Predicting first-year grade point averages at the University of Illinois, human judges correlated .33 with outcomes, equal weighting .60, and cross-validated regression .57.[^s1] For later faculty ratings of Oregon graduate students, the admissions committee reached .19, equal weights .48 and cross-validated regression .38.[^s1] He argued that equal weights win because linear composites are insensitive to modest departures from optimal weights, and that regression weights only pay off once there are something like 15 to 20 observations per predictor.[^s1]

Later work tested this more fairly. Early demonstrations cross-validated regression but not tallying; Czerlinski, Gigerenzer and Goldstein then fitted and tested every strategy on separate halves of 20 real data sets, and tallying still predicted more accurately than multiple regression on average, while take-the-best did better still using about 2.4 cues instead of 7.7.[^s2] Brighton and Gigerenzer caution that the lesson is not that tallying always beats regression but that ignoring weights can reduce error from overfitting.[^s2]

Whether people choose tallying on their own is less clear. In two 2017 experiments with roughly 350 analysed online participants who were *instructed* to use tallying or take-the-best, tallying was faster than take-the-best when cues were colour-coded for quick perception, but was hurt more by time pressure when cues had to be read as text.[^s3] Critics also note that the conditions under which simple heuristics excel, such as costly information and time pressure, may not hold for choices like medical decisions, where people tend to weigh options compensatorily and there is no external criterion of accuracy.[^s4] Hence the *mixed* status: the predictive robustness of equal weights is well established, but evidence on spontaneous human use is limited.[^s2][^s3]

## How to spot it

Look for judgments justified by a count: "they tick more boxes", "four out of five reasons point this way". Checklists and scorecards that give every item one point are institutional tallying.[^s1][^s2]

## How to counter it

Tallying is a strategy to use well rather than a bias to remove. It is ecologically rational when cue validities differ little and cues are not redundant; it suffers when one cue is far more predictive than the rest, where take-the-best fits better.[^s2] It also fails if the cues themselves are poorly chosen or coded in the wrong direction, so audit the cue list against track records.[^s1] When abundant, reliable data exist (well beyond about 15 to 20 cases per cue), fitted weights may earn their keep.[^s1] In preference-based choices with no right answer, such as patient decisions, an explicit weighing of what matters to the person may be more appropriate.[^s4]

## Connections

- It is a kind of **fast-and-frugal heuristic** and a **heuristic** generally.[^s2]
- It was **introduced in** Dawes's 1979 paper "The robust beauty of improper linear models", and Brighton and Gigerenzer credit **Robyn Dawes** with bringing equal-weight prediction to attention.[^s1][^s2]
- It **contrasts with** **take-the-best**: both ignore cue covariances, but tallying uses every cue and ignores weights, while take-the-best uses cue order and stops at one reason.[^s2][^s3]
- It **contrasts with** the **weighted additive rule**, the "proper" compensatory model that estimates a weight for every cue.[^s1]
- Its successes are **explained by** **ecological rationality**: it fits environments where cues matter about equally.[^s2]
- It is **studied in** **judgment and decision making**, for example in time-pressure experiments on how fast people can apply it.[^s3]

## Sources

[^s1]: Dawes, "The robust beauty of improper linear models in decision making", *American Psychologist* 34(7), 1979. https://www.cmu.edu/dietrich/sds/docs/dawes/the-robust-beauty-of-improper-linear-models-in-decision-making.pdf (accessed 2026-12-09)
[^s2]: Brighton & Gigerenzer, "Homo heuristicus: Less-is-more effects in adaptive cognition", *Malaysian Journal of Medical Sciences* 19(4), 2012. https://pmc.ncbi.nlm.nih.gov/articles/PMC3629675 (accessed 2026-12-09)
[^s3]: Bobadilla-Suarez & Love, "Fast or frugal, but not both: Decision heuristics under time pressure", *Journal of Experimental Psychology: Learning, Memory, and Cognition*, 2017. https://discovery-pp.ucl.ac.uk/10038268/1/2017-23585-001.pdf (accessed 2026-12-09)
[^s4]: Pieterse & de Vries, "On the suitability of fast and frugal heuristics for designing values clarification methods in patient decision aids", *Health Expectations* 16(3), 2013. https://pmc.ncbi.nlm.nih.gov/articles/PMC5060669 (accessed 2026-12-09)
