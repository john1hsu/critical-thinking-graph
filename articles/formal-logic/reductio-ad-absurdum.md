---
id: ct:reductio-ad-absurdum
type: ReasoningForm
title: Reductio ad absurdum
aliases: [indirect proof, proof by contradiction, indirect derivation, reduction to the impossible, apagoge]
domain: formal-logic
summary: >-
  The valid pattern of refuting a supposition by showing that it, together with
  accepted premises, leads to a contradiction or other absurdity, and so
  concluding its denial; used positively, it proves a claim by refuting the
  claim's negation.
level: introductory
evidenceStatus: normative
broader: [ct:deductive-reasoning]
related: [ct:modus-tollens, ct:natural-deduction, ct:zeno-of-elea, ct:socratic-method, ct:method-of-counterexample, ct:liar-paradox, ct:principle-of-explosion, ct:prior-analytics, ct:law-of-non-contradiction]
requires: [ct:validity]
relations:
  - {predicate: instanceOf, object: ct:modus-tollens, source: s1, confidence: medium}
  - {predicate: formalizedBy, object: ct:natural-deduction, source: s2, confidence: high}
  - {predicate: challengedBy, object: ct:intuitionistic-logic, source: s3, confidence: high}
  - {predicate: introducedIn, object: ct:prior-analytics, source: s1, confidence: medium}
argumentMap:
  premises:
    - "Suppose, for the sake of argument, that last night's database upgrade caused this morning's outage."
    - "The upgrade was applied only to the European cluster."
    - "If the upgrade caused the outage, clusters that never received it would have stayed up."
    - "The outage took down every region, including clusters that never received the upgrade."
  conclusion: "So the supposition leads to a contradiction, and the database upgrade did not cause the outage."
  verdict: valid
  objections:
    - "The contradiction shows only that the premises cannot all be true together; if the deployment log is wrong and the upgrade reached other regions, the second premise rather than the supposition should be rejected."
sameAs: []
sources:
  - id: s1
    title: "Reductio ad Absurdum"
    publisher: Internet Encyclopedia of Philosophy (Nicholas Rescher, University of Pittsburgh)
    url: https://iep.utm.edu/reductio/
    type: scholarly-encyclopedia
    accessed: 2026-12-05
  - id: s2
    title: "8. Reductio ad Absurdum"
    publisher: "A Concise Introduction to Logic (Craig DeLancey, 2017), Open SUNY Textbooks, Milne Library, SUNY Geneseo"
    url: https://milnepublishing.geneseo.edu/concise-introduction-to-logic/chapter/8-reductio-ad-absurdum/
    type: textbook
    accessed: 2026-12-05
  - id: s3
    title: "Intuitionistic Logic"
    publisher: Stanford Encyclopedia of Philosophy (Joan Moschovakis, Winter 2017 edition)
    url: https://plato.stanford.edu/archives/win2017/entries/logic-intuitionistic/
    type: scholarly-encyclopedia
    accessed: 2026-12-05
  - id: s4
    title: "Zeno of Elea"
    publisher: Stanford Encyclopedia of Philosophy (John Palmer, rev. 2025)
    url: https://plato.stanford.edu/ENTRIES/zeno-elea/
    type: scholarly-encyclopedia
    accessed: 2026-12-05
created: 2026-12-05
---

# Reductio ad absurdum

Reductio ad absurdum ("reduction to absurdity") establishes a claim by showing that denying it is untenable: you suppose the opposite, reason from that supposition, and arrive at something that cannot be accepted, so the supposition has to go.[^s1] In formal logic the absurdity is a contradiction, a sentence and its negation both derived, and the method is usually called indirect proof or indirect derivation.[^s2] It is one of the oldest and most widely used argument patterns in mathematics and philosophy, and an everyday tool for anyone testing whether a proposal or explanation can hold up.[^s1]

## Origin

The Latin name renders a Greek phrase meaning "reduction to the impossible," which recurs in Aristotle's *Prior Analytics*, where Aristotle used the method to demonstrate the syllogistic moods he did not treat as self-evident.[^s1] The practice is older. Zeno of Elea, a younger associate of Parmenides active in the mid-fifth century BCE, built arguments showing that the hypothesis that there are many things yields pairs of contradictory consequences, and in Plato's *Parmenides* he presents his book as turning the opponents' ridicule back on them by showing their hypothesis to be even more absurd.[^s4] Plato's Socrates used the same move in dialectic, and the classical proof that a square's diagonal is incommensurable with its side, attributed to the fifth-century Pythagorean circle, is a textbook reductio.[^s1]

## How it works

Rescher's entry distinguishes three strengths of the "absurd" consequence: a self-contradiction (the strict form), a plain falsehood, and, more loosely, a mere implausibility or ridiculous result.[^s1] In the strict propositional form the logic is simple: if assuming a claim lets you derive its negation, or any contradiction, the claim is refuted. Rescher notes that the pattern can be read as an instance of modus tollens, since the supposition together with established facts implies something that is false.[^s1]

In a natural-deduction system the rule is stated as a proof procedure. To prove a sentence, assume its denial, derive some sentence and its negation, then discharge the assumption and conclude the original sentence; to prove a negation, assume the unnegated sentence and do the same.[^s2] DeLancey's textbook illustrates it with Galileo's 1638 argument against actual infinities: assuming they exist leads both to the natural numbers and the square numbers being the same size (by one-to-one pairing) and to their not being the same size (since some naturals are not squares).[^s2]

The argument map above applies the pattern to a workplace incident review. The team supposes the upgrade caused the outage, combines that with what it knows about where the upgrade was deployed and where the outage struck, and derives a contradiction, so it rejects the supposition and keeps looking for the cause, exactly as the indirect-derivation rule prescribes.[^s2]

## How to apply it

State the supposition explicitly and keep it separate from the background premises you are confident in. Derive consequences step by step until a contradiction or a clearly false result appears. Then ask which assumption to give up. A contradiction shows only that the set of statements cannot all be true; logic alone does not say which member is at fault.[^s2] DeLancey notes that Galileo blamed the assumption of actual infinities, while Cantor later kept actual infinities and rejected instead the premise that a proper subset must be smaller than the whole.[^s2] Rescher extends the same idea to whole doctrines: when a set of commitments is collectively inconsistent, at least one member must be abandoned.[^s1] In practice, discard the supposition only when the other premises are better supported than it is.

The looser "ad ridiculum" version, which rejects a view because its consequences seem implausible rather than contradictory, is weaker: its force depends entirely on how sure you are that the consequence is unacceptable.[^s1]

## Limitations

Intuitionistic logic, developed from the principles L. E. J. Brouwer used from 1907 and formalised by Heyting in 1930, accepts reductio for negative conclusions but not for positive ones.[^s3] Deriving a contradiction from A licenses "not A," but deriving a contradiction from "not A" licenses only "not not A," because intuitionists reject double-negation elimination and the law of excluded middle.[^s3] For this reason intuitionists reject existence proofs that show only that the absence of an object is contradictory without producing one.[^s1] Rescher also separates reductio from reasoning from an impossible supposition (per impossibile), where the aim is to explore consequences, not to refute the supposition.[^s1]

## Connections

Reductio is a form of deductive reasoning and relies on validity: the refutation works only if each step from the supposition really follows.[^s2] Rescher's reading of it as a case of modus tollens supports the `instanceOf` edge, and his note that the Greek name recurs in the *Prior Analytics* supports the link to that work.[^s1] Natural-deduction systems formalize it as the indirect-derivation rule.[^s2] Intuitionistic logic challenges its classical, positive use by rejecting double-negation elimination.[^s3] Zeno's antinomies are its earliest well-documented philosophical use.[^s4] It is close kin to the method of counterexample and Socratic questioning, which likewise expose a position by drawing out consequences its holder cannot accept.[^s1]

## Sources

[^s1]: Nicholas Rescher, "Reductio ad Absurdum", Internet Encyclopedia of Philosophy. https://iep.utm.edu/reductio/ (accessed 2026-12-05)
[^s2]: Craig DeLancey, "8. Reductio ad Absurdum", *A Concise Introduction to Logic*, Open SUNY Textbooks, 2017. https://milnepublishing.geneseo.edu/concise-introduction-to-logic/chapter/8-reductio-ad-absurdum/ (accessed 2026-12-05)
[^s3]: Joan Moschovakis, "Intuitionistic Logic", Stanford Encyclopedia of Philosophy (Winter 2017 edition). https://plato.stanford.edu/archives/win2017/entries/logic-intuitionistic/ (accessed 2026-12-05)
[^s4]: John Palmer, "Zeno of Elea", Stanford Encyclopedia of Philosophy (rev. 2025). https://plato.stanford.edu/ENTRIES/zeno-elea/ (accessed 2026-12-05)
