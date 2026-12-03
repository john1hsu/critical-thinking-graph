---
id: ct:fallacy-of-particular-premises
type: FormalFallacy
title: Fallacy of particular premises
aliases: [two particular premises, fallacy of two particular premises, particular premisses, fallacy of particular premisses]
domain: formal-fallacies
summary: >-
  The syllogistic fallacy of drawing a conclusion from two particular premises
  (I or O statements). Two "some" statements never distribute the terms a valid
  syllogism needs, so every categorical syllogism with two particular premises
  also commits an undistributed middle or an illicit major and is invalid.
level: introductory
evidenceStatus: normative
broader: [ct:formal-fallacy]
related: [ct:rules-of-the-categorical-syllogism, ct:exclusive-premises, ct:undistributed-middle, ct:illicit-major, ct:existential-fallacy, ct:categorical-proposition, ct:method-of-counterexample, ct:venn-diagram-test, ct:syllogism]
requires: [ct:categorical-syllogism, ct:distribution-of-terms, ct:validity]
relations:
  - {predicate: invalidFormOf, object: ct:categorical-syllogism, source: s2, confidence: high}
  - {predicate: introducedIn, object: ct:prior-analytics, source: s1, confidence: medium}
  - {predicate: explainedBy, object: ct:distribution-of-terms, source: s2, confidence: high}
  - {predicate: contrastsWith, object: ct:exclusive-premises, source: s3, confidence: high}
  - {predicate: contrastsWith, object: ct:existential-fallacy, source: s4, confidence: medium}
criticalQuestions:
  - Are both premises "some" statements, so that neither says anything about every member of a class?
  - Which premise is supposed to cover the whole of the middle term, and does either premise actually do that?
  - Could the "some" in the first premise and the "some" in the second premise be different members of the middle class?
  - Can you describe a case where both premises are true and the conclusion is false?
  - Is the arguer relying on an unstated universal claim, such as "all badge holders are on the rota", that should be stated and checked?
argumentMap:
  premises:
    - "Some contractors hold building access badges."
    - "Some badge holders are on the fire-warden rota."
  conclusion: "Some contractors are on the fire-warden rota."
  verdict: invalid
  scheme: ct:categorical-syllogism
  objections:
    - "The contractors who hold badges and the badge holders on the rota may be entirely different people, so both premises can be true while no contractor is a fire warden."
    - "Neither premise says anything about all badge holders, so the middle term never links the two groups."
sameAs: []
sources:
  - id: s1
    title: "Prior Analytics, Book I (trans. A. J. Jenkinson)"
    publisher: "Aristotle, The Internet Classics Archive, MIT"
    url: https://classics.mit.edu/Aristotle/prior.1.i.html
    type: primary
    accessed: 2026-12-03
  - id: s2
    title: "Deductive Logic (1888), Part III, Chapter XI: general rules of syllogism"
    publisher: "George W. J. Stock, Lit2Go edition, Florida Center for Instructional Technology, University of South Florida"
    url: https://etc.usf.edu/lit2go/189/deductive-logic/3917/part-3-chapter-11/
    type: textbook
    accessed: 2026-12-03
  - id: s3
    title: "54. Rules of the Syllogism (logic e-text)"
    publisher: "Jacques Maritain Center, University of Notre Dame"
    url: https://www3.nd.edu/~maritain/jmc/etext/logic-54.htm
    type: academic
    accessed: 2026-12-03
  - id: s4
    title: "Syllogistic Fallacies: Existential Fallacy"
    publisher: "Philosophy 103: Introduction to Logic, Lander University (Lee C. Archie)"
    url: https://philosophy.lander.edu/logic/existential_fall.html
    type: academic
    accessed: 2026-12-03
created: 2026-12-03
---

# Fallacy of particular premises

The fallacy of particular premises is committed by any categorical syllogism whose two premises are both particular, that is, both I statements ("Some A are B"), both O statements ("Some A are not B"), or one of each.[^s2][^s3] The traditional rule it breaks is that at least one premise of a valid syllogism must be universal; older textbooks put it bluntly as "two particular premisses prove nothing".[^s2] Because the fault lies in the form, no choice of subject matter can make such a syllogism valid.[^s3]

## Origin

Aristotle already recorded the point while working through the figures in the *Prior Analytics*. Discussing the first figure, he notes that no syllogism results when both premises are particular, whether affirmative, negative, or mixed, and he shows it by giving terms for which the premises hold but no conclusion follows.[^s1] Later logicians summed up the general rules of the syllogism in Latin memory verses, and this one reads *Nil sequitur geminis ex particularibus unquam*: nothing ever follows from twin particulars.[^s3] Nineteenth-century textbooks such as George Stock's *Deductive Logic* (1888) then listed it among the general rules and, importantly, proved it from the more basic rules about distribution instead of treating it as a separate axiom.[^s2]

## How it works

The rule is a corollary. A term is distributed when a statement says something about every member of its class: an I statement distributes neither term, and an O statement distributes only its predicate.[^s2] Stock's proof runs through the possible cases. Two negative premises are already ruled out by a separate rule, so the remaining pairs are II, IO and OI.[^s2] With two I premises, no term at all is distributed, so the middle term is undistributed and the syllogism commits the fallacy of the undistributed middle.[^s2][^s3] With one I and one O premise, only one term is distributed, the predicate of the O statement. If that term is the middle, the conclusion must be negative because one premise is, and a negative conclusion distributes its predicate, the major term, which the premises never distributed. That is an illicit major.[^s2] So every case collapses into one of the two distribution errors.[^s2][^s3]

The argument map above shows the everyday shape. Some contractors hold badges, and some badge holders are on the fire-warden rota, but the two "some" groups need not overlap. If the badge-holding contractors and the badge-holding fire wardens are different people, both premises are true and the conclusion is false.[^s3] The Notre Dame text makes the same point with a vivid counterexample: from "some men are rich" and "some men are ignorant" one could equally "prove" that some rich men are poor.[^s3]

## How to spot it

Classify each premise by quantity. If neither premise is an A ("All A are B") or an E ("No A are B") statement, stop: no conclusion follows, whatever the conclusion says.[^s2][^s3] In mood notation, any mood whose first two letters are both I or O, as in IIA, IOO or OIO, is invalid on this ground.[^s2] In ordinary talk, watch for chains of "some", "many", "a few" or "certain" claims that are meant to connect two groups through a shared third group, such as "some of our suppliers use this platform, and some platform users have had data breaches, so some of our suppliers have had breaches".[^s3]

## How to counter it

Ask whether the members picked out by each premise are the same ones; usually nothing guarantees it. Then build a counterexample in which both premises hold and the conclusion fails, such as a rota made up entirely of in-house staff.[^s2][^s3] If the arguer actually believes a universal claim ("every badge holder is on the rota"), ask them to state it so it can be checked, since that change can rescue validity. Keep two neighbouring rules apart: two universal premises with a particular conclusion raise the different problem of existential import, the existential fallacy, on the modern Boolean reading.[^s4]

## Connections

- **Invalid form of the categorical syllogism.** Every mood with two particular premises is invalid.[^s2]
- **Explained by the distribution of terms.** Stock derives the rule from the requirements that the middle term be distributed and that no term be distributed in the conclusion unless it is distributed in a premise.[^s2]
- **Introduced in the *Prior Analytics*.** Aristotle notes that no syllogism follows when both premises are particular.[^s1]
- **Contrasts with exclusive premises.** The scholastic rules pair the two: nothing follows from two negative premises, and nothing follows from two particular ones.[^s3]
- **Contrasts with the existential fallacy.** That fallacy runs the other way on quantity: a particular conclusion drawn from two universal premises.[^s4]
- **Related to the undistributed middle and illicit major,** the two errors that every case of this fallacy also commits.[^s2]

## Sources

[^s1]: Aristotle, *Prior Analytics*, Book I, trans. A. J. Jenkinson, The Internet Classics Archive, MIT. https://classics.mit.edu/Aristotle/prior.1.i.html (accessed 2026-12-03)
[^s2]: George W. J. Stock, *Deductive Logic* (1888), Part III, Chapter XI, Lit2Go, University of South Florida. https://etc.usf.edu/lit2go/189/deductive-logic/3917/part-3-chapter-11/ (accessed 2026-12-03)
[^s3]: "54. Rules of the Syllogism", logic e-text, Jacques Maritain Center, University of Notre Dame. https://www3.nd.edu/~maritain/jmc/etext/logic-54.htm (accessed 2026-12-03)
[^s4]: L. C. Archie, "Existential Fallacy", Philosophy 103: Introduction to Logic, Lander University. https://philosophy.lander.edu/logic/existential_fall.html (accessed 2026-12-03)
