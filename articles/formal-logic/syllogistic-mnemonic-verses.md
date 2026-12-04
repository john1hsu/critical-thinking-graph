---
id: ct:syllogistic-mnemonic-verses
type: Technique
title: Syllogistic mnemonic verses
aliases: [Barbara Celarent mnemonic, Barbara Celarent verses, syllogism mnemonics, mood names of the syllogism, Barbara Celarent Darii Ferio]
domain: formal-logic
summary: >-
  The medieval Latin verses ("Barbara, Celarent, Darii, Ferio...") whose
  nineteen code words name every useful valid mood of the categorical
  syllogism. Their vowels give the mood and their consonants encode how to
  reduce it to the first figure, so checking a syllogism against the list
  quickly exposes an invalid mood.
level: intermediate
evidenceStatus: normative
broader: [ct:categorical-syllogism]
related: [ct:rules-of-the-categorical-syllogism, ct:venn-diagram-test, ct:syllogism, ct:prior-analytics, ct:fallacy-of-particular-premises, ct:existential-import, ct:categorical-proposition]
requires: [ct:categorical-syllogism, ct:categorical-proposition]
relations:
  - {predicate: detects, object: ct:fallacy-of-particular-premises, source: s2, confidence: high}
  - {predicate: detects, object: ct:exclusive-premises, source: s2, confidence: high}
  - {predicate: introducedBy, object: ct:william-of-sherwood, source: s1, confidence: medium}
  - {predicate: introducedIn, object: ct:introductiones-in-logicam, source: s1, confidence: medium}
  - {predicate: contrastsWith, object: ct:method-of-counterexample, source: s4, confidence: medium}
sameAs: []
sources:
  - id: s1
    title: "William of Sherwood (Summer 2026 Edition)"
    publisher: "Stanford Encyclopedia of Philosophy (Sara L. Uckelman, rev. 2024)"
    url: https://plato.stanford.edu/archives/sum2026/entries/william-sherwood/
    type: scholarly-encyclopedia
    accessed: 2026-12-04
  - id: s2
    title: "Deductive Logic (1888), Part III, Chapter XIV: Of the determination of the moods that are valid in the four figures"
    publisher: "George W. J. Stock, Lit2Go edition, Florida Center for Instructional Technology, University of South Florida"
    url: https://etc.usf.edu/lit2go/189/deductive-logic/3920/part-3-chapter-14/
    type: textbook
    accessed: 2026-12-04
  - id: s3
    title: "Mediaeval syllogisms (lecture slides, Informatics 1A)"
    publisher: "School of Informatics, University of Edinburgh (2023)"
    url: https://opencourse.inf.ed.ac.uk/sites/default/files/https/opencourse.inf.ed.ac.uk/inf1a/2023/mediaeval-syllogisms.pdf
    type: academic
    accessed: 2026-12-04
  - id: s4
    title: "Aristotle's Syllogistic (course handout, Philosophy 433)"
    publisher: "S. Marc Cohen, University of Washington (2007)"
    url: https://staff.washington.edu/smcohen/433/Syllogistic.pdf
    type: academic
    accessed: 2026-12-04
created: 2026-12-04
---

# Syllogistic mnemonic verses

The syllogistic mnemonic verses are a short Latin poem whose made-up words, Barbara, Celarent, Darii, Ferio and their companions, each name one valid mood of the categorical syllogism.[^s2][^s3] Medieval students memorised them as a checklist: a syllogism whose mood and figure match a word in the verse is valid, and one that matches nothing is not.[^s2][^s3] Each word also tells the reader how to prove its mood from the four "perfect" first-figure moods.[^s3]

## Origin

Aristotle proved which premise combinations yield a conclusion, but the familiar mood names came from later commentators.[^s4] The oldest surviving version of the "Barbara, Celarent" verse is in the *Introductiones in logicam* of William of Sherwood, an English logician who probably taught at Paris between about 1235 and 1250; the Stanford Encyclopedia entry notes that he may have invented it.[^s1] The same entry records earlier attempts, including the name "Festino" in a manuscript from no later than 1200, and reports Norman Kretzmann's view that differences between Sherwood's and Peter of Spain's verses point to an older version both drew on.[^s1] Peter of Spain's widely used *Summulae* spread the device through the universities.[^s1] The verse remained standard in logic textbooks into the nineteenth century, where George Stock's *Deductive Logic* (1888) prints it as the summary of the valid moods.[^s2]

## How it works

The code has two layers.

**Vowels give the mood.** A, E, I and O stand for the four categorical statements: universal affirmative, universal negative, particular affirmative and particular negative, with A and I taken from *affirmo* and E and O from *nego*.[^s1][^s3] The first three vowels of a word give the major premise, the minor premise and the conclusion, so *Darii* is AII and *Cesare* is EAE.[^s3] The verse groups the words by figure, so position in the poem tells you where the middle term sits.[^s2]

**Consonants give the proof.** In the standard reading, the initial letter names the first-figure mood the word reduces to (a B-word reduces to Barbara, a C-word to Celarent, and so on). Inside the word, *s* means convert the preceding statement simply, *p* means convert it *per accidens* (by limitation), *m* means swap the premises, and *c* marks a proof by contradiction.[^s3] Sherwood's own key differs in places; for instance he reads *b* and *r* together as the sign of an indirect proof.[^s1]

Stock counts 24 valid combinations of mood and figure across the four figures. Five are "subaltern" moods whose conclusions are weaker than the premises allow, so the verse leaves them unnamed and names the remaining 19.[^s2] Reading the vowels down each line also yields the special rules of each figure; for example, the second figure proves only negative conclusions and the third only particular ones.[^s2]

## How to apply it

1. **Put the argument in standard form.** Identify the conclusion and its subject (minor term) and predicate (major term), then the premise that contains each.[^s2]
2. **Read off mood and figure.** Write the three letters and note where the middle term falls.[^s3][^s4]
3. **Look it up.** Suppose a finance lead argues: "Every expense claim over the limit needs director sign-off; some travel claims are over the limit; so some travel claims need director sign-off." That is AII in the first figure, which is *Darii*, so the form is valid.[^s3] Compare: "Some vendors are certified; some certified firms are local; so some vendors are local." No word in the verse begins with two particular premises (I or O), so the form fails. This is the fallacy of particular premises.[^s2]
4. **Use the consonants if you need a proof.** For a non-first-figure mood, follow its letters to reduce it to the first-figure mood named by its initial.[^s3]

**When to use it.** It is quick for anyone who already parses arguments into standard form, and it doubles as a reminder of the general rules. The list contains no mood with two negative premises (exclusive premises) and none with two particular premises.[^s2]

**Pitfalls.** The verse only checks form; it says nothing about whether the premises are true. It also builds in traditional existential import. Cohen notes that on the modern predicate-logic reading, Darapti and Felapton are valid only if the middle term has members, so a match in the verse is not a modern validity guarantee for those moods.[^s4] A missing match shows a mood is invalid, but to persuade someone it helps to give a counterexample, which is the method Cohen's handout uses to disprove invalid moods.[^s4]

## Connections

- **Detects the fallacy of particular premises.** Stock's table of valid moods, which the verse summarises, includes no mood with two particular premises.[^s2]
- **Detects exclusive premises.** No valid mood in that table has two negative premises.[^s2]
- **Introduced by William of Sherwood, in the *Introductiones in logicam*.** His text holds the oldest surviving version of the verse, though earlier partial attempts existed.[^s1]
- **Contrasts with the method of counterexample.** The verse checks membership in a list of valid moods; Cohen shows invalidity by building premises that are true while the conclusion is false.[^s4]
- **Related to the rules of the categorical syllogism and the Venn diagram test,** two other ways to decide the same question. Stock notes that the figure rules can be read from the verse's vowels.[^s2]
- **Related to existential import,** which separates the traditional list from the modern Boolean reading.[^s4]

## Sources

[^s1]: Sara L. Uckelman, "William of Sherwood", Stanford Encyclopedia of Philosophy (Summer 2026 Edition). https://plato.stanford.edu/archives/sum2026/entries/william-sherwood/ (accessed 2026-12-04)
[^s2]: George W. J. Stock, *Deductive Logic* (1888), Part III, Chapter XIV, Lit2Go, University of South Florida. https://etc.usf.edu/lit2go/189/deductive-logic/3920/part-3-chapter-14/ (accessed 2026-12-04)
[^s3]: "Mediaeval syllogisms", Informatics 1A lecture slides, School of Informatics, University of Edinburgh (2023). https://opencourse.inf.ed.ac.uk/sites/default/files/https/opencourse.inf.ed.ac.uk/inf1a/2023/mediaeval-syllogisms.pdf (accessed 2026-12-04)
[^s4]: S. Marc Cohen, "Aristotle's Syllogistic", Philosophy 433 handout, University of Washington (2007). https://staff.washington.edu/smcohen/433/Syllogistic.pdf (accessed 2026-12-04)
