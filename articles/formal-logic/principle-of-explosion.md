---
id: ct:principle-of-explosion
type: Principle
title: Principle of explosion
aliases: [ex contradictione quodlibet, ex falso quodlibet, ECQ, explosion, from a contradiction anything follows]
domain: formal-logic
summary: >-
  The principle of classical logic that from a contradiction, a statement
  together with its negation, any statement whatsoever validly follows; logics
  that reject it are called paraconsistent.
level: intermediate
evidenceStatus: normative
broader: [ct:logical-consequence, ct:validity]
related: [ct:logical-consistency, ct:disjunctive-syllogism, ct:reductio-ad-absurdum, ct:liar-paradox, ct:law-of-non-contradiction, ct:dialetheism, ct:propositional-logic]
requires: [ct:validity, ct:logical-consistency]
relations:
  - {predicate: introducedBy, object: ct:william-of-soissons, source: s1, confidence: medium}
  - {predicate: formalizedBy, object: ct:natural-deduction, source: s4, confidence: high}
  - {predicate: challengedBy, object: ct:paraconsistent-logic, source: s2, confidence: high}
  - {predicate: challengedBy, object: ct:relevance-logic, source: s3, confidence: high}
  - {predicate: studiedIn, object: ct:propositional-logic, source: s4, confidence: high}
sameAs: []
sources:
  - id: s1
    title: "Paraconsistent Logic"
    publisher: Stanford Encyclopedia of Philosophy (Priest, Tanaka and Weber; substantive revision 2026)
    url: https://plato.stanford.edu/ENTRIES/logic-paraconsistent/
    type: scholarly-encyclopedia
    accessed: 2026-12-08
  - id: s2
    title: "Paraconsistent Logic"
    publisher: Internet Encyclopedia of Philosophy (Zach Weber)
    url: https://iep.utm.edu/para-log/
    type: scholarly-encyclopedia
    accessed: 2026-12-08
  - id: s3
    title: "Relevance Logic"
    publisher: Stanford Encyclopedia of Philosophy (Edwin Mares; substantive revision 2020)
    url: https://plato.stanford.edu/ENTRIES/logic-relevance/
    type: scholarly-encyclopedia
    accessed: 2026-12-08
  - id: s4
    title: "forallx:Cambridge (2018 release), §§11, 26.7, 30"
    publisher: "P.D. Magnus and Tim Button, University of Cambridge, CC BY 4.0"
    url: https://www.homepages.ucl.ac.uk/~uctytbu/forallxcam.pdf
    type: textbook
    accessed: 2026-12-08
created: 2026-12-08
---

# Principle of explosion

The principle of explosion says that from a contradiction, any statement at all follows. In symbols: from A and not-A, infer B, where B may be absolutely anything. Its Latin names are *ex contradictione quodlibet* ("from a contradiction, anything") and *ex falso quodlibet*. Logicians call a consequence relation *explosive* when any contradiction entails any conclusion, and classical logic is explosive, as are most standard alternatives, intuitionist logic included.[^s1] The principle explains why classical logic treats an inconsistent set of premises as a catastrophe rather than a local flaw: once a contradiction is in, the set proves everything.[^s2]

## Origin

No ancient logician seems to have endorsed the principle; Aristotle even accepted a "connexive" principle that pulls the other way.[^s1] The debate began in twelfth-century Paris over what makes an inference good. According to the Stanford Encyclopedia, William of Soissons, of Adam Balsham's Parvipontanian school, found the argument for explosion that is now usually credited to C. I. Lewis. Later, Duns Scotus and his followers accepted a containment view of consequence, while the Cologne School of the late fifteenth century rejected disjunctive syllogism, a step the argument needs.[^s1] When Boole, Frege, Russell and Hilbert built modern classical logic from the late nineteenth century, explosion came with it as standard.[^s1][^s2]

## How it works

There are two ways to see why classical logic accepts the principle. The semantic route uses the definition of entailment: premises entail a conclusion when no valuation makes all the premises true and the conclusion false.[^s4] A set of sentences is inconsistent when no valuation makes them all true.[^s4] So if the premises include A and not-A, no valuation can make them all true, and the test for entailment is passed whatever the conclusion is. The validity is vacuous, but it is validity.

The proof-theoretic route is the argument Lewis made famous. Suppose A and not-A. From A, infer "A or B" (a disjunction needs only one true part). From "A or B" and not-A, disjunctive syllogism gives B.[^s3] Since B was arbitrary, anything follows.[^s2] The open textbook *forallx:Cambridge* builds the principle into natural deduction as a basic rule, "X" for e**X**plosion. Given a contradiction you may write down any sentence, because, as the book says, contradictions simply cannot be true. It then uses that rule to derive disjunctive syllogism, which then counts as a derived rule.[^s4]

A workplace example shows what this means in practice. A project tracker says that every task due Friday is assigned to Dana, and also that the Friday budget review is unassigned. Taken together, those records are inconsistent. A strictly classical reasoner could validly "derive" from them that the launch date is next Tuesday or that the office is closing.[^s2] No one would accept that derivation. The everyday response is to treat the clash as a sign that one record is wrong and to fix it, not as a licence to conclude anything, which is the distinction between inconsistency and triviality that paraconsistent logicians draw.[^s2]

## How to apply it

- **Treat contradictions as alarms.** In a classical setting, inconsistent premises make every argument from them valid and none of them informative, so a valid argument from such premises can never be sound.[^s4]
- **Use it in proofs.** Explosion does real work in case analysis. When one branch of a proof by cases yields a contradiction, explosion lets that branch reach whatever conclusion the other branches reach.[^s4]
- **Quarantine inconsistency in messy data.** Large databases often hold conflicting records, and a reasoner that explodes on the first clash becomes useless. That is a main practical motive for paraconsistent approaches.[^s1]
- **Keep classical logic where it fits.** Weber notes that for sudoku, taxes or murder mysteries, classical reasoning works perfectly well.[^s2]

## Evidence and limitations

Explosion is a principle of classical logic, not an empirical claim. Its status is debated because many reasoners find it counterintuitive: the premises often have nothing to do with the conclusion.[^s3] Relevance logicians diagnose this as a failure of relevance and require, at minimum, that premises and conclusion share some content (the variable-sharing property). Mainstream relevance logicians block Lewis's argument by rejecting disjunctive syllogism, a move the Stanford entry calls one of the field's most controversial.[^s3] Paraconsistent logicians more broadly define their logics as those that deny explosion. They argue that inconsistent theories, such as Bohr's early model of the atom, conflicting legal codes and naive set theory, can be useful without being trivial.[^s1][^s2] Weber separates inconsistency (some A and not-A both hold) from triviality (every sentence holds). Only triviality means that a theory has gone completely wrong.[^s2] Rejecting explosion does not mean accepting true contradictions. Paraconsistency is a property of a consequence relation, while dialetheism is a view about truth, and most paraconsistent logics are not dialetheic.[^s1]

## Connections

- **Introduced by William of Soissons.** The Stanford entry says he discovered the argument for explosion in the twelfth century, though it is now usually named after C. I. Lewis.[^s1]
- **Formalized by natural deduction.** Textbook systems state explosion as a basic rule and use it to derive disjunctive syllogism.[^s4]
- **Studied in propositional logic.** Its classical validity follows from the truth-table definitions of entailment and inconsistency.[^s4]
- **Challenged by paraconsistent logic.** Paraconsistency is defined as the denial of explosion.[^s2][^s1]
- **Challenged by relevance logic.** Relevance logicians reject the inference because premise and conclusion need share no content, and they block Lewis's proof at disjunctive syllogism.[^s3]
- **Related to disjunctive syllogism, logical consistency and reductio ad absurdum.** Disjunctive syllogism is the key step in Lewis's proof. Explosion is why inconsistency is fatal in classical terms, and reductio uses a derived contradiction to reject an assumption.[^s3][^s4]
- **Related to the liar paradox and dialetheism.** Paradoxes such as the liar push some logicians to accept true contradictions, which they can do only with a logic that does not explode.[^s1]

## Sources

[^s1]: Priest, Tanaka & Weber, "Paraconsistent Logic", *Stanford Encyclopedia of Philosophy* (substantive revision 17 April 2026), Intro, §§1.1–1.3, 2.1–2.2. https://plato.stanford.edu/ENTRIES/logic-paraconsistent/ (accessed 2026-12-08)
[^s2]: Weber, "Paraconsistent Logic", *Internet Encyclopedia of Philosophy*, §§1–2. https://iep.utm.edu/para-log/ (accessed 2026-12-08)
[^s3]: Mares, "Relevance Logic", *Stanford Encyclopedia of Philosophy* (substantive revision 13 November 2020), Intro and §5. https://plato.stanford.edu/ENTRIES/logic-relevance/ (accessed 2026-12-08)
[^s4]: Magnus & Button, *forallx:Cambridge* (released 22 September 2018), §§11.3–11.4, 26.7, 30.2. https://www.homepages.ucl.ac.uk/~uctytbu/forallxcam.pdf (accessed 2026-12-08)
