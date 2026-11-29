---
id: ct:quantifier-scope
type: Concept
title: Quantifier scope
aliases: [scope of a quantifier, relative scope of quantifiers, quantifier scope ambiguity]
domain: formal-logic
summary: >-
  The stretch of a sentence or formula that a quantifier such as "every" or
  "some" governs and in which it binds its variable; when two quantifiers (or a
  quantifier and a negation) interact, which one takes wider scope fixes what
  the sentence says, so a sentence whose wording allows either order is
  ambiguous.
level: intermediate
evidenceStatus: normative
broader: [ct:predicate-logic]
related: [ct:exists-forall-to-forall-exists-inference, ct:quantifier-shift-fallacy, ct:de-re-de-dicto-distinction, ct:modal-scope-fallacy, ct:ambiguity, ct:amphiboly, ct:truth-tree]
requires: [ct:predicate-logic]
relations:
  - {predicate: formalizedBy, object: ct:predicate-logic, source: s1, confidence: high}
  - {predicate: introducedIn, object: ct:begriffsschrift, source: s2, confidence: medium}
  - {predicate: studiedIn, object: ct:linguistics, source: s3, confidence: high}
sameAs: []
sources:
  - id: s1
    title: "Quantifiers and Quantification"
    publisher: Stanford Encyclopedia of Philosophy (Gabriel Uzquiano, substantive revision 2022)
    url: https://plato.stanford.edu/entries/quantification/
    type: scholarly-encyclopedia
    accessed: 2026-11-29
  - id: s2
    title: "Frege's Logic"
    publisher: Stanford Encyclopedia of Philosophy (Roy T. Cook, 2023)
    url: https://plato.stanford.edu/ENTRIES/frege-logic/
    type: scholarly-encyclopedia
    accessed: 2026-11-29
  - id: s3
    title: "Quantifier Scope Ambiguities"
    publisher: "Katalin É. Kiss and Jürgen Pafel, in The Wiley Blackwell Companion to Syntax, 2nd ed. (eds. M. Everaert and H. van Riemsdijk), Wiley, 2017; author copy, University of Stuttgart"
    url: https://www.ling.uni-stuttgart.de/institut/ilg/team/Dateien/KissPafel-2017-Quantifier-scope-ambiguities.pdf
    type: textbook
    accessed: 2026-11-29
  - id: s4
    title: "3.3.2: Quantifier Scope, Bound Variables, and Free Variables"
    publisher: "A Modern Formal Logic Primer (Paul Teller), Vol. II, Humanities LibreTexts"
    url: https://human.libretexts.org/Bookshelves/Philosophy/Logic_and_Reasoning/A_Modern_Formal_Logic_Primer_(Teller)/03%3A_Volume_II-_Predicate_Logic/3.03%3A_More_about_Quantifiers/3.3.02%3A_Quantifier_Scope_Bound_Variables_and_Free_Variables
    type: textbook
    accessed: 2026-11-29
created: 2026-11-29
---

# Quantifier scope

A quantifier's scope is the part of a sentence or formula that it governs. In the formal language of first-order logic, when a formula has the shape ∀x B, the subformula B is called the scope of that quantifier, and every occurrence of x inside B is bound by it.[^s1] Teller's logic primer gives the working rule that a quantifier, like a negation sign, applies to the shortest full sentence that follows it; anything outside that stretch is untouched by it.[^s4] The idea matters to critical thinkers because ordinary language does not always show which of two quantifiers is meant to govern the other, and the two orderings can say very different things.[^s3]

## Origin

Modern quantificational logic, with quantifier symbols that bind variables, begins with Gottlob Frege's *Begriffsschrift* of 1879, which displaced the syllogistic tradition's handful of fixed quantified forms.[^s1] Frege's device for generality was the concavity, a notch in the horizontal content stroke holding a German letter; Cook describes it as the Begriffsschrift's counterpart of the universal quantifier, and how far it reaches along the stroke marks what it governs.[^s2] In linguistics, scope became a central topic in the 1960s and 1970s. Kiss and Pafel trace accounts from transformational treatments of negative quantifiers through generative semantics to the proposal by Chomsky and Robert May that sentences have a level of Logical Form, built by a rule of Quantifier Raising that moves quantified phrases to positions where their scope is explicit.[^s3]

## How it works

Within a formula, scope settles binding. A variable is bound when it falls inside the scope of a quantifier on that same letter and free otherwise, and a quantifier binds only occurrences that are still free within its scope.[^s4] Scope also limits substitution: a term may replace a variable only if doing so does not drag it inside the scope of a quantifier that would capture it.[^s1]

Between quantifiers, scope settles dependence. Kiss and Pafel define one quantifier as taking scope over another when its interpretation does not depend on the other's; direct scope follows word order, inverse scope reverses it.[^s3] Their textbook case, "Some man danced with every woman", can mean that one man danced with all of them, or that each woman had a partner, possibly a different one each time.[^s3]

A workplace version: an audit memo says "A senior partner signed off on every engagement." Read with "a senior partner" taking wide scope, it claims one person reviewed the whole portfolio, which is a concentration-of-review risk. Read with "every engagement" taking wide scope, it only claims that each file has some partner's signature. A reader who assumes the first reading may wrongly conclude there is a single accountable reviewer; one who assumes the second may miss a bottleneck. Quantifiers also interact with negation in the same way: "Many of the tests didn't pass" can deny passing to many tests or deny that many passed.[^s3]

## How to apply it

1. When a claim contains two quantity words ("every", "some", "a", "no", "many") or a quantity word plus "not", write out each possible order explicitly.[^s3]
2. Paraphrase each reading in plain words: "there is one X such that every Y…" versus "for each Y there is some X…".[^s3]
3. In formal work, draw a line from each quantifier to the variable occurrences it binds, and use different letters for different quantifiers so scopes cannot be confused.[^s4]
4. Ask the speaker which reading they intend, or check which reading the available evidence supports, before drawing a conclusion that only follows from the stronger one.[^s3][^s1]

## Evidence and limitations

As a definition in logic, scope is normative and exact: in a formal language every quantifier has one determinate scope.[^s1] Natural language is messier. Kiss and Pafel note that intuition alone does not reveal which structures produce each reading, and that preferences depend on lexical choices; May observed, for example, that a subject with "each" or "all" can behave differently from one with "every".[^s3] Languages also differ: in Hungarian, quantifiers move visibly, and surface order fixes scope, so two-quantifier sentences of the English kind are not ambiguous there.[^s3] Linguistic theories of how scope is computed remain disputed, but the logical distinction between the readings is not.[^s3][^s1]

## Connections

- **Formalized by predicate logic.** First-order syntax defines scope and binding precisely and makes each reading a distinct formula.[^s1]
- **Introduced in the Begriffsschrift.** Frege's concavity notation was the first quantifier device whose reach marks what it governs.[^s2]
- **Studied in linguistics.** Syntax and semantics investigate how natural languages express and resolve relative scope, including Quantifier Raising and visible quantifier movement.[^s3]
- **Related forms and fallacies.** Because quantifiers take scope relative to other quantifiers, negation and further operators, several nodes in this graph turn on the same question of which element is outermost: the exists-forall to forall-exists inference, the quantifier shift fallacy, the de re/de dicto distinction and the modal scope fallacy (see those articles for their own sources). Kiss and Pafel stress that scope ambiguity differs from lexical ambiguity, because intuition does not reveal which structures produce the readings; no single word carries the two meanings, so in this graph it sits nearer amphiboly than equivocation.[^s3]

## Sources

[^s1]: G. Uzquiano, "Quantifiers and Quantification", Stanford Encyclopedia of Philosophy (rev. 2022), §§1, 1.1.1. https://plato.stanford.edu/entries/quantification/ (accessed 2026-11-29)
[^s2]: R. T. Cook, "Frege's Logic", Stanford Encyclopedia of Philosophy (2023), §2.1.5. https://plato.stanford.edu/ENTRIES/frege-logic/ (accessed 2026-11-29)
[^s3]: K. É. Kiss and J. Pafel, "Quantifier Scope Ambiguities", *The Wiley Blackwell Companion to Syntax*, 2nd ed., Wiley, 2017. https://www.ling.uni-stuttgart.de/institut/ilg/team/Dateien/KissPafel-2017-Quantifier-scope-ambiguities.pdf (accessed 2026-11-29)
[^s4]: P. Teller, *A Modern Formal Logic Primer*, Vol. II, §3.3.2 "Quantifier Scope, Bound Variables, and Free Variables", Humanities LibreTexts. https://human.libretexts.org/Bookshelves/Philosophy/Logic_and_Reasoning/A_Modern_Formal_Logic_Primer_(Teller)/03%3A_Volume_II-_Predicate_Logic/3.03%3A_More_about_Quantifiers/3.3.02%3A_Quantifier_Scope_Bound_Variables_and_Free_Variables (accessed 2026-11-29)
