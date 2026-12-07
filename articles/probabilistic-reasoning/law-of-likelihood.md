---
id: ct:law-of-likelihood
type: Principle
title: Law of likelihood
aliases: [likelihood law, likelihoodist principle of evidential favouring]
domain: probabilistic-reasoning
summary: >-
  The principle that an observation favours one hypothesis over a rival just
  when the hypothesis makes the observation more probable than the rival does,
  P(E | H1) > P(E | H2), with the ratio of the two probabilities measuring how
  strongly. Evidence on this view is always comparative.
level: intermediate
evidenceStatus: normative
broader: [ct:statistical-reasoning]
related: [ct:likelihood-ratio, ct:bayesian-reasoning, ct:probabilistic-modus-tollens, ct:null-hypothesis-significance-testing, ct:conditional-probability, ct:falsifiability, ct:evidence, ct:karl-popper]
requires: [ct:conditional-probability]
relations:
  - {predicate: counteracts, object: ct:probabilistic-modus-tollens, source: s3, confidence: high}
  - {predicate: contrastsWith, object: ct:bayesian-reasoning, source: s1, confidence: high}
  - {predicate: contrastsWith, object: ct:null-hypothesis-significance-testing, source: s2, confidence: medium}
  - {predicate: contrastsWith, object: ct:falsifiability, source: s2, confidence: medium}
sameAs: []
sources:
  - id: s1
    title: "Likelihood Ratios, Likelihoodism, and the Law of Likelihood (supplement to Inductive Logic)"
    publisher: "Stanford Encyclopedia of Philosophy (Hawthorne, Spring 2023 archive)"
    url: https://plato.stanford.edu/archives/spr2023/entries/logic-inductive/sup-likelihood.html
    type: scholarly-encyclopedia
    accessed: 2026-12-07
  - id: s2
    title: "What Is Wrong with Intelligent Design?"
    publisher: "The Quarterly Review of Biology 82(1), 3-8 (Sober, 2007), PhilArchive copy"
    url: https://philarchive.org/archive/SOBWIW
    type: peer-reviewed
    accessed: 2026-12-07
  - id: s3
    title: "Intelligent design and probability reasoning"
    publisher: "International Journal for Philosophy of Religion 52(2), 65-80 (Sober, 2002), PhilPapers record"
    url: https://api.philpapers.org/rec/SOBIDA
    type: peer-reviewed
    accessed: 2026-12-07
  - id: s4
    title: "A Law of Likelihood for Composite Hypotheses"
    publisher: "arXiv preprint 0901.0463 (Zhang)"
    url: https://arxiv.org/pdf/0901.0463
    type: preprint
    accessed: 2026-12-07
  - id: s5
    title: "Evidence and Evolution: The Logic Behind the Science (front matter and contents)"
    publisher: "Cambridge University Press (Sober, 2008)"
    url: https://assets.cambridge.org/97805218/71884/frontmatter/9780521871884_frontmatter.pdf
    type: primary
    accessed: 2026-12-07
created: 2026-12-07
---

# Law of likelihood

The law of likelihood says when a piece of evidence supports one hypothesis over another. An observation E favours hypothesis H1 over a rival H2 exactly when E is more probable if H1 is true than if H2 is true, that is, when P(E | H1) > P(E | H2). The likelihood ratio P(E | H1) / P(E | H2) then measures how strongly the evidence favours H1 over H2.[^s1] The principle is comparative by design: it says nothing about whether a hypothesis is supported or undermined on its own, only how it fares against a named rival.[^s3]

## Origin

The principle is associated with the philosopher Ian Hacking, whose 1965 book *Logic of Statistical Inference* gave it its name, and it was developed into a full account of statistical evidence by the statisticians A. W. F. Edwards (1972) and Richard Royall (1997).[^s4][^s2] Edwards and Royall are the leading defenders of likelihoodism, the view that likelihood ratios alone should be used to assess what data say, with prior probabilities left out.[^s1] The philosopher Elliott Sober has used the law in debates about testing in biology, giving it a central place in his 2008 book *Evidence and Evolution*, which sets likelihoodism beside Bayesianism and frequentism.[^s5][^s2]

## How it works

Take a quality team that finds 3 faulty units in a batch of 200. Hypothesis H1 says the line is running normally, with a 1% fault rate; H2 says a machine has drifted and the rate is now 3%. Working out the binomial probabilities, 3 faults in 200 has a probability of about 0.18 under H1 and about 0.09 under H2, so the batch favours "running normally" over "drifted" by a ratio of roughly 2 to 1. That is weak evidence, and it does not say how likely either hypothesis is. Had the batch shown no faults at all, the ratio would have been about 59 to 1 in favour of H1. The ratio grades the evidence; turning it into a probability for either hypothesis needs more.[^s1]

The example also shows what the law rules out. Any exact count of faults has a fairly low probability under any hypothesis, so a low probability alone cannot count against a hypothesis.[^s2] Sober argues that plausible hypotheses often assign low probability to what is observed, especially with large data sets, and that a hypothesis can say an observation is improbable without being refuted by it.[^s2] What matters is whether some rival makes the observation more probable.[^s3]

## How to apply it

When someone argues "this result would be very unlikely if H were true, so H is probably false", ask what the alternative hypothesis is and how probable the result would be under it. Sober puts the point as a slogan: testing is comparative, and a test needs observations on which the rivals disagree.[^s2] If no alternative is named, or the alternative makes no definite prediction, the observation cannot count against H however improbable it is under H.[^s3] To move from "the evidence favours H1" to "H1 is probably true", add prior probabilities and apply Bayes' theorem; the likelihood ratio is the part of that calculation that reflects the evidence.[^s1]

## Limitations and critiques

The law is not uncontested. Its natural home is simple hypotheses that fix exact probabilities; for composite hypotheses such as "the fault rate is above 2%", likelihoods are not well defined without some weighting over the cases, which likelihoodists regard as too subjective.[^s1] A preprint by Zhang proposes extending the law to composite hypotheses, but notes that Royall and others left it silent on them.[^s4] Bayesians can derive the law from their support functions, but likelihoodists, who reject prior probabilities, have to take it as a basic axiom.[^s1] Followers of Fisher and of Neyman and Pearson reject the law's account of evidential support, preferring error probabilities.[^s1] And because it compares only the hypotheses on the table, the law gives no warning if the true explanation is a third one nobody wrote down.

## Connections

- **Counteracts the probabilistic modus tollens.** Sober argues that modus ponens has a probabilistic analogue but modus tollens does not: a hypothesis that makes an observation improbable is not thereby made improbable, and evidence must be weighed against a rival instead.[^s3]
- **Contrasts with Bayesian reasoning.** Bayesian support functions entail the law, but likelihoodists stop at the likelihood ratio and refuse to compute posterior probabilities from priors.[^s1]
- **Contrasts with null hypothesis significance testing.** Fisher's test looks at how improbable the data are under one hypothesis; Sober argues that from a very improbable outcome it does not follow that the hypothesis is false.[^s2]
- **Contrasts with falsifiability.** Popper's criterion cannot handle probabilistic hypotheses, which are never strictly refuted by an improbable observation; the law replaces refutation with comparative favouring.[^s2]
- **Related to the likelihood-ratio framework.** The ratio the law uses to measure strength of evidence is the quantity that framework reports; both rest on conditional probabilities of the evidence under each hypothesis.[^s1]

## Sources

[^s1]: James Hawthorne, "Likelihood Ratios, Likelihoodism, and the Law of Likelihood", supplement to "Inductive Logic", Stanford Encyclopedia of Philosophy (Spring 2023 archive). https://plato.stanford.edu/archives/spr2023/entries/logic-inductive/sup-likelihood.html (accessed 2026-12-07)
[^s2]: Elliott Sober (2007), "What Is Wrong with Intelligent Design?", *The Quarterly Review of Biology* 82(1), 3-8. https://philarchive.org/archive/SOBWIW (accessed 2026-12-07)
[^s3]: Elliott Sober (2002), "Intelligent design and probability reasoning", *International Journal for Philosophy of Religion* 52(2), 65-80, PhilPapers record and abstract. https://api.philpapers.org/rec/SOBIDA (accessed 2026-12-07)
[^s4]: Zhiwei Zhang, "A Law of Likelihood for Composite Hypotheses", arXiv preprint 0901.0463. https://arxiv.org/pdf/0901.0463 (accessed 2026-12-07)
[^s5]: Elliott Sober (2008), *Evidence and Evolution: The Logic Behind the Science*, Cambridge University Press, front matter and contents. https://assets.cambridge.org/97805218/71884/frontmatter/9780521871884_frontmatter.pdf (accessed 2026-12-07)
