---
id: ct:hexagon-of-opposition
type: Framework
title: Hexagon of opposition
aliases: [logical hexagon, Blanché's hexagon, hexagon of Blanché]
domain: formal-logic
summary: >-
  An extension of the square of opposition, associated with Robert Blanché,
  that adds two corners: U ("all or none", the disjunction of A and E) and Y
  ("some but not all", the conjunction of I and O). It gives the strict,
  everyday sense of "some" its own place and shows that the subcontraries I
  and O can be true together.
level: intermediate
evidenceStatus: normative
broader: [ct:formal-logic]
related: [ct:square-of-opposition, ct:categorical-proposition, ct:illicit-subcontrary, ct:conversational-implicature, ct:existential-import, ct:rules-of-immediate-inference]
requires: [ct:square-of-opposition, ct:categorical-proposition]
relations:
  - {predicate: detects, object: ct:illicit-subcontrary, source: s1, confidence: medium}
  - {predicate: introducedBy, object: ct:robert-blanche, source: s3, confidence: high}
  - {predicate: appliedIn, object: ct:modal-logic, source: s3, confidence: high}
sameAs: []
sources:
  - id: s1
    title: "New Light on the Square of Oppositions and Its Nameless Corner"
    publisher: "Logical Investigations, Institute of Philosophy, Russian Academy of Sciences (Béziau)"
    url: https://iphras.ru/uplfile/root/logic/log10/Li_10_Beziau.pdf
    type: peer-reviewed
    accessed: 2026-12-10
  - id: s2
    title: "Universe restriction in the logic of language"
    publisher: "Pieter A. M. Seuren, Max Planck Institute for Psycholinguistics (author's copy, University of Groningen)"
    url: https://www.let.rug.nl/hoeksema/seuren.pdf
    type: academic
    accessed: 2026-12-10
  - id: s3
    title: "The metalogical hexagon of opposition"
    publisher: "Argumentos: Revista de Filosofia, Universidade Federal do Ceará (Béziau, 2013)"
    url: https://repositorio.ufc.br/bitstream/riufc/23785/1/2013_art_jybeziau.pdf
    type: peer-reviewed
    accessed: 2026-12-10
created: 2026-12-10
---

# Hexagon of opposition

The hexagon of opposition, or logical hexagon, enlarges the traditional square of opposition from four corners to six. Beside the familiar A ("all S are P"), E ("no S are P"), I ("some S are P") and O ("some S are not P"), it adds a U corner, read "all or none" (A or E), and a Y corner, read "some but not all" (I and O).[^s1][^s3] The result can be drawn as two interlocking triangles: a triangle of contraries (A, E, Y), any two of which cannot both be true, and a triangle of subcontraries (I, O, U), any two of which cannot both be false.[^s1][^s3]

## Origin

The six-cornered figure is most closely tied to the French philosopher Robert Blanché, who set it out in a 1953 article in *Theoria* and developed it in his 1966 book *Structures intellectuelles*.[^s1][^s3] Seuren notes that similar extensions were proposed around the same time by Paul Jacoby and Augustin Sesmat, so Blanché was one of several independent sources.[^s2] The underlying worry is older: the nineteenth-century logician William Hamilton argued that ordinary "some" means "some but not all", whereas logicians read it as "at least one, perhaps all".[^s2] Jean-Yves Béziau later revived interest in the hexagon, arguing that the square leaves the everyday meaning of "some" without a corner and that the hexagon supplies it.[^s1]

## How it works

The square captures only the logician's weak "some". The hexagon keeps that reading at I, and adds Y for the strict reading that excludes "all".[^s1] Because Y is defined as I together with O, the figure makes visible something the square states only in its rules: the two particular propositions are compatible, and their joint truth is a distinct, coherent position.[^s1][^s3] U is the negation of Y; it says the class is uniform, either wholly in or wholly out.[^s2]

Take a workplace example. A team lead reports, "Some of the branch printers failed the firmware update." On the weak reading this is I, and it is consistent with every printer failing. On the strict reading it is Y, and it also asserts O: some printers did *not* fail. A colleague who hears the remark and concludes "so it is false that some printers updated fine" has treated I and O as rivals. On the hexagon, I and O sit together beneath Y, which marks the case where both are true, so no conclusion about O follows from I alone.[^s1]

The structure is not limited to quantifiers. Béziau shows the same six positions for modal notions (necessary, impossible, possible, not necessary, contingent, and non-contingent) and for metalogical notions such as a formula being a consequence of a theory, incompatible with it, or independent of it.[^s3] Seuren applies hexagonal patterns to verbs like *order*, *permit* and *forbid*, and to causative verbs, to explain which positions natural languages lexicalise and which they leave without a word.[^s2]

## How to apply it

1. When an argument uses "some", ask which corner is meant: I (at least one, maybe all) or Y (some but not all).[^s1]
2. If the speaker means Y, record both halves, the I part and the O part, as separate claims that each need support.[^s1][^s3]
3. If the speaker means I, do not slide to "not all": the U and A positions remain open.[^s2]
4. Check any inference between I and O against the subcontrary triangle: one being true never makes the other false.[^s1][^s3]

The main pitfall is assuming that the hexagon settles what "some" means in a given sentence. It only lays out the options; context still decides which one the speaker intended.[^s2]

## Connections

The hexagon **detects** the illicit subcontrary fallacy: by placing the joint truth of I and O at its own corner, Y, it shows directly that inferring the falsity of one subcontrary from the truth of the other is unwarranted.[^s1] It was **introduced by** Robert Blanché, whose hexagon Béziau describes as combining a triangle of contrariety with a triangle of subcontrariety.[^s3] It is **applied in** modal logic, where the same six positions organise necessity, possibility and contingency.[^s3] It extends the square of opposition and its categorical proposition corners, and it bears on conversational implicature, since the strict "some but not all" reading that Y captures is the everyday one Hamilton and later linguists discussed.[^s1][^s2]

## Sources

[^s1]: Béziau, "New Light on the Square of Oppositions and Its Nameless Corner", *Logical Investigations*. https://iphras.ru/uplfile/root/logic/log10/Li_10_Beziau.pdf (accessed 2026-12-10)
[^s2]: Seuren, "Universe restriction in the logic of language". https://www.let.rug.nl/hoeksema/seuren.pdf (accessed 2026-12-10)
[^s3]: Béziau, "The metalogical hexagon of opposition", *Argumentos* 5(10), 2013, pp. 111–122. https://repositorio.ufc.br/bitstream/riufc/23785/1/2013_art_jybeziau.pdf (accessed 2026-12-10)
