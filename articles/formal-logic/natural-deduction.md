---
id: ct:natural-deduction
type: Method
title: Natural deduction
aliases: [natural deduction system, Fitch-style proof, Gentzen-style natural deduction, ND]
domain: formal-logic
summary: >-
  A family of proof systems for formal logic in which a conclusion is derived
  from premises and temporary assumptions, using a pair of introduction and
  elimination rules for each connective and subproofs whose assumptions are
  later discharged, rather than from a fixed list of axioms.
level: intermediate
evidenceStatus: normative
broader: [ct:formal-logic]
related: [ct:truth-table, ct:truth-tree, ct:quantifier-rules, ct:modus-ponens, ct:modus-tollens, ct:disjunctive-syllogism, ct:propositional-logic, ct:predicate-logic, ct:logical-consequence, ct:soundness, ct:prior-analytics, ct:stoic-logic, ct:reductio-ad-absurdum]
requires: [ct:propositional-logic, ct:validity]
relations:
  - {predicate: introducedBy, object: ct:gerhard-gentzen, source: s1, confidence: high}
  - {predicate: introducedBy, object: ct:stanislaw-jaskowski, source: s2, confidence: high}
  - {predicate: influencedBy, object: ct:jan-lukasiewicz, source: s2, confidence: medium}
  - {predicate: contrastsWith, object: ct:axiomatic-system, source: s2, confidence: high}
  - {predicate: contrastsWith, object: ct:truth-table, source: s3, confidence: high}
  - {predicate: studiedIn, object: ct:formal-logic, source: s2, confidence: high}
sameAs: []
sources:
  - id: s1
    title: "Natural Deduction Systems in Logic"
    publisher: "Stanford Encyclopedia of Philosophy (Hazen, rev. 2026)"
    url: https://plato.stanford.edu/entries/natural-deduction/
    type: scholarly-encyclopedia
    accessed: 2026-12-02
  - id: s2
    title: "Natural Deduction"
    publisher: "Internet Encyclopedia of Philosophy (Andrzej Indrzejczak, University of Łódź)"
    url: https://iep.utm.edu/natural-deduction/
    type: scholarly-encyclopedia
    accessed: 2026-12-02
  - id: s3
    title: "forall x: Calgary. An Introduction to Formal Logic"
    publisher: "P. D. Magnus, T. Button, J. R. Loftis, R. Trueman, A. Thomas-Bolduc and R. Zach, Open Logic Project (CC BY 4.0)"
    url: https://forallx.openlogicproject.org/forallxyyc.html
    type: textbook
    accessed: 2026-12-02
  - id: s4
    title: "A History of Natural Deduction and Elementary Logic Textbooks"
    publisher: "Francis Jeffry Pelletier, hosted by the Department of Logic and Cognitive Science, Adam Mickiewicz University"
    url: https://logic.amu.edu.pl/images/f/fb/Pelletierhistory.pdf
    type: academic
    accessed: 2026-12-02
created: 2026-12-02
---

# Natural deduction

Natural deduction is a style of proof system for formal logic built around the way people argue when they say "suppose, for the sake of argument, that A". A proof may introduce a temporary assumption, reason from it inside a *subproof*, and then close that subproof and discharge the assumption, for example by concluding "if A then X".[^s1] Most writers treat this use of subproofs as the defining feature.[^s1] The Internet Encyclopedia of Philosophy adds two more marks of a genuine system: each logical constant is characterised by introduction and elimination rules instead of axioms, and the prover has wide freedom to choose a strategy, including direct proof, indirect proof and proof by cases.[^s2]

## Origin

The method arose as a reaction to axiomatic logic in the style of Frege and Hilbert, where every proof starts from a fixed stock of axioms. Logicians saw those proofs as artificial next to the proofs mathematicians actually write.[^s2] Pelletier recounts that Jan Łukasiewicz, in his 1926 Warsaw seminar, observed that mathematicians reason from arbitrary assumptions and challenged his students to build a system that worked that way yet proved the same theorems.[^s4] Stanisław Jaśkowski gave a first version at a 1927 congress and published his full system in 1934. Working independently, Gerhard Gentzen published his "calculus of natural deduction" in 1934–35, with an intuitionistic version (NJ) and a classical one (NK).[^s2][^s1] Frederic Fitch's 1952 textbook streamlined Jaśkowski's boxes into the indented vertical lines most courses now use.[^s1][^s4] Through Quine (1950), Fitch, Copi (1954) and Suppes (1957) the method spread into elementary logic teaching, and the IEP describes it as the prevailing approach in Anglo-American logic courses.[^s4][^s2]

## How it works

Each connective gets a rule for introducing it and a rule for using (eliminating) it.[^s1] Conjunction elimination takes "A and B" to either conjunct; conditional elimination is modus ponens; conditional introduction opens a subproof assuming A and, once B is reached, closes it and concludes "if A then B".[^s3] Negation introduction concludes "not A" from a subproof in which A leads to a contradiction, which is the formal version of reductio ad absurdum.[^s3][^s1] Rules of this kind, which close a subproof, are called rules of supposition or discharge.[^s1]

A workplace example follows the textbook's pattern for chaining conditionals.[^s3] An engineer knows two things: if the schema migration runs, the orders table locks; and if the orders table locks, checkout goes down. To prove "if the migration runs, checkout goes down", she *assumes* the migration runs, applies modus ponens twice to reach "checkout goes down", and then discharges the assumption by conditional introduction. The proof shows why the conclusion follows, not merely that it does, which is the advantage the *forall x* authors claim over truth tables, besides avoiding tables that grow to thousands of rows.[^s3]

The main bookkeeping rule is that nothing obtained inside a closed subproof may be cited later, because it depended on an assumption that is no longer in force. *forall x* shows that ignoring this rule would let a proof derive any sentence letter from any other.[^s3]

Several notations exist. Gentzen wrote proofs as trees with the conclusion at the root; Jaśkowski used boxes or numbered prefixes; Fitch used vertical bars; and Suppes tagged each line with the set of assumptions it depends on.[^s4][^s2] The SEP notes that translating a proof between the tree and Fitch styles is largely mechanical, and that proof theorists tend to prefer trees while textbook writers prefer Fitch.[^s1]

## How to apply it

1. Write the premises above a line, then look at the main connective of the goal: a conditional goal calls for assuming its antecedent, a negated goal for assuming its opposite and hunting for a contradiction.[^s3]
2. Work backwards from the goal and forwards from the premises until the two meet, opening nested subproofs where needed.[^s3]
3. Close every subproof explicitly, and cite only lines that are still "live".[^s3]
4. Know which logic your rules give. Dropping indirect proof (inferring A from a subproof where not-A yields a contradiction) leaves intuitionistic logic; the SEP highlights that natural deduction makes this comparison unusually clear.[^s3][^s1]

## Evidence and limitations

As a normative method its standing rests on proofs, not experiments. *forall x* states that its system is sound and complete for truth-functional logic, so derivability coincides with validity, although the full proof is beyond its scope.[^s3] Getting the quantifier rules right has been harder: the SEP reports that Copi's textbook went through several editions with incorrect systems.[^s1] The IEP also cautions that whether these systems really reconstruct ordinary reasoning is disputable, and that a normalised proof can be exponentially longer than the original.[^s2] Pelletier argues that "natural" rules are neither necessary nor sufficient for a system to count as natural deduction.[^s4]

## Connections

- **Introduced by Gentzen and Jaśkowski.** Both published independent systems in 1934; the SEP and the IEP name them as the founders.[^s1][^s2]
- **Influenced by Łukasiewicz.** His 1926 seminar posed the problem Jaśkowski solved.[^s2][^s4]
- **Contrasts with axiomatic systems.** Natural deduction replaces axioms with freely introduced, dischargeable assumptions and paired rules.[^s2]
- **Contrasts with truth tables.** Both test validity, but proofs display the reasoning and scale to arguments where tables become impractical.[^s3]
- **Studied in formal logic.** Its quantifier component is covered by the quantifier rules; its rules include modus ponens and the formal reductio.[^s2][^s1]

## Sources

[^s1]: Allen Hazen, "Natural Deduction Systems in Logic", Stanford Encyclopedia of Philosophy (rev. 2026). https://plato.stanford.edu/entries/natural-deduction/ (accessed 2026-12-02)
[^s2]: Andrzej Indrzejczak, "Natural Deduction", Internet Encyclopedia of Philosophy. https://iep.utm.edu/natural-deduction/ (accessed 2026-12-02)
[^s3]: P. D. Magnus, T. Button et al., *forall x: Calgary. An Introduction to Formal Logic*, Open Logic Project. https://forallx.openlogicproject.org/forallxyyc.html (accessed 2026-12-02)
[^s4]: Francis Jeffry Pelletier, "A History of Natural Deduction and Elementary Logic Textbooks". https://logic.amu.edu.pl/images/f/fb/Pelletierhistory.pdf (accessed 2026-12-02)
