---
id: ct:quantifier-rules
type: Technique
title: Quantifier rules
aliases: [quantification rules, rules of quantifier inference, UI UG EI EG, instantiation and generalization rules]
domain: formal-logic
summary: >-
  The four proof rules for moving between quantified statements and their
  instances in predicate logic (universal instantiation, existential
  generalization, existential instantiation and universal generalization),
  together with the restrictions on the last two that stop a proof from
  passing from "something" or a single named case to "everything".
level: intermediate
evidenceStatus: normative
broader: [ct:predicate-logic, ct:natural-deduction]
related: [ct:quantifier-scope, ct:exists-forall-to-forall-exists-inference, ct:illicit-subalternation, ct:quantifier-shift-fallacy, ct:method-of-counterexample, ct:rules-of-immediate-inference, ct:truth-tree]
requires: [ct:predicate-logic, ct:validity]
relations:
  - {predicate: counteracts, object: ct:illicit-subalternation, source: s1, confidence: medium}
  - {predicate: detects, object: ct:quantifier-shift-fallacy, source: s4, confidence: medium}
  - {predicate: partOf, object: ct:natural-deduction, source: s1, confidence: high}
  - {predicate: influencedBy, object: ct:gerhard-gentzen, source: s1, confidence: medium}
  - {predicate: studiedIn, object: ct:predicate-logic, source: s4, confidence: high}
sameAs: []
sources:
  - id: s1
    title: "Natural Deduction Systems in Logic"
    publisher: "Stanford Encyclopedia of Philosophy (Hazen, rev. 2026)"
    url: https://plato.stanford.edu/entries/natural-deduction/
    type: scholarly-encyclopedia
    accessed: 2026-12-01
  - id: s2
    title: "9.3: Constructing Proofs"
    publisher: "PHIL 240 Introduction to Logic lecture notes, Texas A&M University"
    url: https://phil240.tamu.edu/LectureNotes/9.3.pdf
    type: academic
    accessed: 2026-12-01
  - id: s3
    title: "Quantifier Generalization Rules"
    publisher: "Logic primer, chapter 11, Occidental College"
    url: https://sites.oxy.edu/traiger/logic/primer/chapter11/generalization-rules.html
    type: academic
    accessed: 2026-12-01
  - id: s4
    title: "Chapter 12: Methods of Proof for Quantifiers"
    publisher: "S. Marc Cohen, PHIL 120 course notes, University of Washington"
    url: https://faculty.washington.edu/smcohen/120/Chapter12.pdf
    type: academic
    accessed: 2026-12-01
  - id: s5
    title: "13. Reasoning with quantifiers"
    publisher: "A Concise Introduction to Logic, Milne Open Textbooks (SUNY Geneseo)"
    url: https://milnepublishing.geneseo.edu/concise-introduction-to-logic/chapter/13-reasoning-with-quantifiers/
    type: textbook
    accessed: 2026-12-01
  - id: s6
    title: "UI, EG, EI, and UG Strengthened Versions"
    publisher: "Peter Suber, logic course notes, Earlham College"
    url: https://legacy.earlham.edu/~peters/courses/log/ei-ug.htm
    type: academic
    accessed: 2026-12-01
created: 2026-12-01
---

# Quantifier rules

The quantifier rules are the inference rules that let a proof in predicate logic take a quantified statement apart into an instance and build a quantified statement back up from one. Textbooks usually give four. Universal instantiation (UI) passes from "everything is F" to "a is F" for any name a; existential generalization (EG) passes from "a is F" to "something is F". Both are unrestricted.[^s2][^s3] Existential instantiation (EI) passes from "something is F" to "c is F", where c is a fresh name standing for whatever the something is; universal generalization (UG) passes from "c is F" to "everything is F". These two carry restrictions, and the restrictions are what make the system sound.[^s2][^s1]

## Origin

Natural deduction, the style of proof the rules belong to, was introduced independently by Gerhard Gentzen and Stanisław Jaśkowski in 1934. In Gentzen-style systems universal introduction and existential elimination are subproof rules: the generalized term must not appear in any outside assumption, and the term used for an existential witness must not appear in the conclusion.[^s1] Mid-century textbooks by Quine (1950), Copi (1954) and Kalish and Montague (1964) replaced the subproofs with direct EI and UG steps hedged by restrictions on the instantial terms.[^s1] Getting those restrictions right proved hard: the Stanford Encyclopedia reports that Copi's book went through several editions with incorrect systems, and that several published articles pointed out the errors.[^s1] Later course notes keyed to Copi state the final version as one convention governing all four rules, plus extra conditions on UG and EI.[^s6]

## How it works

The restrictions exist because the unrestricted rules would be unsound. Used without them, EI followed by UG would take a proof from "something is A" to "everything is A" in two steps.[^s1] A typical statement of the safeguards runs as follows. For EI, the new name must not occur earlier in the proof or in the conclusion. For UG, the name being generalized must not occur in a premise, in a line obtained by EI, or in the generalization itself.[^s2]

Workplace example: an auditor writes "invoice 1047 has a duplicate charge, so every invoice has a duplicate charge". In symbols this is UG on a constant that appears in a premise, the first restriction's textbook case; the Texas A&M notes illustrate it with "Socrates is snub-nosed, so everyone is".[^s2] UG is legitimate only when the instance is arbitrary, meaning nothing assumed about that name sets it apart from anything else, so a single named case cannot be generalized.[^s3] The EI restriction blocks a quieter error. From "some laptop in the bin is cracked" and "some laptop in the bin is a 2024 model", reusing one name for both witnesses would prove that some laptop is a cracked 2024 model, which does not follow. Textbooks make the same point with "there are dogs and there are cats", which would yield something that is both.[^s2][^s5]

## How to apply it

1. Translate each premise and the conclusion into quantified form, keeping the order of the quantifiers as written.[^s4]
2. Instantiate existentials first, each with a brand-new name, and then instantiate universals to those names; UI may use any name, EI may not.[^s2][^s5]
3. Before any UG step, check the name: it must not appear in a premise, in a line obtained by EI, or in the result. If it does, the step is illegal and the conclusion has not been shown.[^s2][^s4]
4. If no legal derivation can be found, look for a counter-instance. Cohen's notes show that the naive rules ("from any instance, infer the generalization") yield arguments with true premises and false conclusions.[^s4]

The main pitfall is treating the restrictions as bookkeeping. Each one corresponds to a way an argument can move from some cases to all cases or merge separate witnesses into one. A further caution is that the exact wording varies between textbooks, so a proof should follow the restrictions of the system it uses.[^s1][^s6]

## Connections

- **Counteracts illicit subalternation.** The upward form of illicit subalternation infers "all S are P" from "some S are P". The restrictions on EI and UG are what stop a proof from deriving a universal from an existential. Without them, the SEP notes, such a step takes only two lines.[^s1]
- **Detects the quantifier shift fallacy.** Cohen's notes show that "every x has some y" may not be switched to "some y for every x". They state the UG restriction that stops it: no constant introduced by EI after the generalized name may appear in the line being generalized.[^s4]
- **Part of natural deduction, influenced by Gentzen.** The rules are the quantifier component of natural-deduction systems that descend from Gentzen and Jaśkowski's 1934 work. The Quine and Copi versions recast Gentzen's subproof rules as restricted single steps.[^s1]
- **Studied in predicate logic.** The rules are the proof methods that predicate logic adds to propositional logic to handle "every" and "some".[^s4]

## Sources

[^s1]: Allen Hazen, "Natural Deduction Systems in Logic", Stanford Encyclopedia of Philosophy (rev. 2026). https://plato.stanford.edu/entries/natural-deduction/ (accessed 2026-12-01)
[^s2]: "9.3: Constructing Proofs", PHIL 240 Introduction to Logic lecture notes, Texas A&M University. https://phil240.tamu.edu/LectureNotes/9.3.pdf (accessed 2026-12-01)
[^s3]: "Quantifier Generalization Rules", logic primer chapter 11, Occidental College. https://sites.oxy.edu/traiger/logic/primer/chapter11/generalization-rules.html (accessed 2026-12-01)
[^s4]: S. Marc Cohen, "Chapter 12: Methods of Proof for Quantifiers", PHIL 120 course notes, University of Washington. https://faculty.washington.edu/smcohen/120/Chapter12.pdf (accessed 2026-12-01)
[^s5]: "13. Reasoning with quantifiers", A Concise Introduction to Logic, Milne Open Textbooks (SUNY Geneseo). https://milnepublishing.geneseo.edu/concise-introduction-to-logic/chapter/13-reasoning-with-quantifiers/ (accessed 2026-12-01)
[^s6]: Peter Suber, "UI, EG, EI, and UG Strengthened Versions", logic course notes, Earlham College. https://legacy.earlham.edu/~peters/courses/log/ei-ug.htm (accessed 2026-12-01)
