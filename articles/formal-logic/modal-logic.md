---
id: ct:modal-logic
type: Field
title: Modal logic
aliases: [logic of necessity and possibility, normal modal logic, alethic modal logic]
domain: formal-logic
summary: >-
  The branch of formal logic that studies valid reasoning with "necessarily"
  and "possibly" (written as box and diamond operators), and by extension with
  related notions such as obligation, knowledge, belief and time, by adding
  modal operators and axioms such as K, T, 4 and 5 to classical logic.
level: intermediate
evidenceStatus: normative
broader: [ct:formal-logic]
related: [ct:possible-worlds-semantics, ct:modal-scope-fallacy, ct:de-re-de-dicto-distinction, ct:hexagon-of-opposition, ct:propositional-logic, ct:predicate-logic, ct:saul-kripke, ct:material-conditional, ct:validity]
requires: [ct:propositional-logic, ct:validity]
relations:
  - {predicate: introducedBy, object: ct:clarence-irving-lewis, source: s2, confidence: high}
  - {predicate: influencedBy, object: ct:aristotle, source: s3, confidence: medium}
  - {predicate: contrastsWith, object: ct:material-conditional, source: s2, confidence: high}
  - {predicate: appliedIn, object: ct:computer-science, source: s3, confidence: high}
sameAs: []
sources:
  - id: s1
    title: "Modal Logic, Spring 2022 edition"
    publisher: Stanford Encyclopedia of Philosophy (James Garson)
    url: https://plato.stanford.edu/archives/spr2022/entries/logic-modal/
    type: scholarly-encyclopedia
    accessed: 2026-12-11
  - id: s2
    title: "Modern Origins of Modal Logic, Summer 2017 edition"
    publisher: Stanford Encyclopedia of Philosophy (Roberta Ballarin)
    url: https://plato.stanford.edu/archives/sum2017/entries/logic-modal-origins/
    type: scholarly-encyclopedia
    accessed: 2026-12-11
  - id: s3
    title: "Modal Logic: A Contemporary View"
    publisher: Internet Encyclopedia of Philosophy
    url: https://iep.utm.edu/modal-lo/
    type: scholarly-encyclopedia
    accessed: 2026-12-11
  - id: s4
    title: "Boxes and Diamonds: An Open Introduction to Modal Logic"
    publisher: Open Logic Project (Richard Zach)
    url: https://bd.openlogicproject.org
    type: textbook
    accessed: 2026-12-11
created: 2026-12-11
---

# Modal logic

Modal logic is the part of formal logic that studies how "necessarily" and "possibly" behave in valid reasoning. Strictly, it is the logic of those two notions; more broadly, the same machinery is used for logics of obligation and permission (deontic logic), of time (temporal logic) and of belief or knowledge (doxastic and epistemic logic).[^s1] Necessity is written □ ("box") and possibility ◇ ("diamond"), and each can be defined from the other: "possibly A" means "not necessarily not-A".[^s1][^s4] For a critical thinker the payoff is precision. Everyday arguments constantly slide between "this must be so", "this could be so" and "this is so", and modal logic says exactly which of those moves are valid.[^s1]

## Origin

Interest in modal reasoning is ancient: Aristotle already worked on a calculus of modal syllogisms, and medieval logicians continued that work.[^s3] The modern field began with C. I. Lewis. In a 1912 paper in *Mind* he objected to the "paradoxes of material implication" in Russell and Whitehead's logic, such as the theorem that a false statement implies every statement.[^s2] His fix was strict implication, defined as "it is not possible that p is true and q false", which he developed in 1914 and in *A Survey of Symbolic Logic* (1918). In *Symbolic Logic* (1932), written with C. H. Langford, he set out five systems, S1 to S5.[^s2] Rudolf Carnap linked logical truth to Leibniz's idea of possible worlds in the early 1940s and argued that S5 suits logical necessity.[^s2] The relational ("possible-worlds") semantics now standard was developed in the late 1950s and early 1960s, with Saul Kripke's papers of 1959 and 1963 the best known and Stig Kanger's 1957 work an earlier version.[^s3]

## How it works

The weakest standard system, K (named after Kripke), is classical propositional logic plus two principles. The necessitation rule says that whatever is a theorem is necessarily true. The distribution axiom says that if "A implies B" is necessary, then A being necessary makes B necessary.[^s1][^s3] Stronger systems add axioms that match different readings of the box:[^s1]

- **T (also called M):** □A → A. What is necessary is actually true. Right for logical necessity, wrong for obligation.[^s1]
- **4:** □A → □□A. Necessary truths are necessarily necessary; adding it to T gives S4.[^s1]
- **5:** ◇A → □◇A. Possibilities are necessarily possible; adding it to T gives S5.[^s1]
- **D:** what is obligatory must be permitted. The deontic version of T fails, since what ought to be is often not the case, so deontic logic uses D instead.[^s1]

On the semantic side, a model is a set of worlds (or states) linked by an accessibility relation. "□A" is true at a world when A is true at every world it can access, and "◇A" when A is true at some accessible world.[^s1][^s3] The axioms then correspond to properties of the relation: T to reflexivity, 4 to transitivity, B to symmetry, 5 to the Euclidean property and D to seriality.[^s1] This is why the contemporary view treats box and diamond as bounded quantifiers over the points of a directed graph.[^s3] [[possible-worlds-semantics]] covers the countermodel technique built on this idea.

**Workplace example.** A project lead reasons: "Our contract makes it necessary that, if the client signs, we deliver by June. The client has signed. So it is necessary that we deliver by June." In modal notation the premise is □(S → D) together with S. K licenses only the conclusion D (we deliver by June), not □D. Treating the first premise as S → □D is the [[modal-scope-fallacy]], and the difference matters. It is now fixed that the team delivers, but not in a sense that holds whatever happens, so a renegotiation is still conceivable.[^s1][^s3]

## Uses and limitations

Modal logic is now used well beyond philosophy. It appears in mathematics (Gödel, and Tarski's topological work), in linguistics (Montague), in computer science (dynamic and temporal logics of programs, description logics and reasoning about knowledge), and in game theory.[^s3] Open textbooks teach it through normal modal logics, relational semantics, axiomatic and tableau proofs, intuitionistic logic and counterfactual conditionals.[^s4]

Its main limitation for practical reasoning is that no single system is "the" logic of necessity. Which axioms hold depends on which kind of necessity is meant, so an argument may be valid in S5 and invalid in T or D.[^s1] Lewis's systems also show that some modal logics (S1 to S3) are non-normal and fall outside the neat K-based family.[^s2] A careful reader should therefore ask which sense of "must" or "can" an argument uses before judging whether a modal step is valid.

## Connections

- **Broader:** modal logic extends classical formal logic and [[propositional-logic]] with modal operators, so propositional logic is a prerequisite.[^s1][^s4]
- **Introduced by C. I. Lewis:** his strict-implication systems S1–S5 founded the modern field.[^s2]
- **Contrasts with the material conditional:** Lewis built strict implication as a rival to material implication, whose paradoxes he rejected.[^s2]
- **Influenced by Aristotle:** the modal syllogistic is the field's ancient precursor.[^s3]
- **Applied in computer science:** dynamic, temporal and description logics are modal logics.[^s3]
- **Related:** [[possible-worlds-semantics]] supplies its standard semantics; the [[modal-scope-fallacy]] and the [[de-re-de-dicto-distinction]] are scope errors it diagnoses; the [[hexagon-of-opposition]] is applied to modal statements.[^s1][^s3]

## Sources

[^s1]: Garson, "Modal Logic", Stanford Encyclopedia of Philosophy, Spring 2022 edition. https://plato.stanford.edu/archives/spr2022/entries/logic-modal/ (accessed 2026-12-11)
[^s2]: Ballarin, "Modern Origins of Modal Logic", Stanford Encyclopedia of Philosophy, Summer 2017 edition. https://plato.stanford.edu/archives/sum2017/entries/logic-modal-origins/ (accessed 2026-12-11)
[^s3]: "Modal Logic: A Contemporary View", Internet Encyclopedia of Philosophy. https://iep.utm.edu/modal-lo/ (accessed 2026-12-11)
[^s4]: Zach, *Boxes and Diamonds: An Open Introduction to Modal Logic*, Open Logic Project. https://bd.openlogicproject.org (accessed 2026-12-11)
