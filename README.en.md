# Chaperone-mediated protein folding: the Hsp70/DnaK and GroEL–GroES chaperonin folding machinery

- Date: 2026-12-06 19:09 (Asia/Shanghai)
- Field: Chemistry (biochemistry) — intracellular protein-folding machinery
- Status: Open — formal statement, NOT proved

## Background

Proteins must fold into specific three-dimensional structures to function. In the 1950s Christian Anfinsen showed in classic experiments that a purified protein can refold spontaneously after denaturant removal, and that the linear amino-acid sequence carries the information needed to reach the native structure; this was long generalized to imply that folding inside the cell likewise proceeds spontaneously.

Around 1989, F. Ulrich Hartl (then at LMU Munich, later at the Max Planck Institute of Biochemistry) and Arthur L. Horwich (Yale University School of Medicine) studied yeast mitochondrial mutants in which precursor proteins were successfully imported across the mitochondrial membrane but failed to fold and assemble. The mutated gene encoded the mitochondrial heat-shock protein Hsp60, a member of the chaperonin family homologous to bacterial GroEL. This provided direct evidence that protein folding in the living cell requires assistance from binding proteins — molecular chaperones — rather than being a purely spontaneous process.

Public milestones in this line of work include:

- Cheng, Hallberg, Horwich (1989), Nature 337, 620–625: mitochondrial heat-shock protein hsp60 is essential for assembly of proteins imported into yeast mitochondria.
- Ostermann, Horwich, Neupert, Hartl (1989), Nature 341, 125–130: protein folding in mitochondria requires complex formation with hsp60 and ATP hydrolysis; assisted folding of a monomeric polypeptide was established using imported dihydrofolate reductase (DHFR) as a model.
- Langer, Lu, Echols, Flanagan, Hayer, Hartl (1992), Nature 356, 683–689: DnaK (Hsp70 family), DnaJ and GroEL act successively along the chaperone-mediated folding pathway.
- Houry, Frishman, Eckerskorn, Lottspeich, Hartl (1999), Nature 402, 147–154: identification of in vivo protein substrates of GroEL.

Two main chaperone systems are established. Hsp70 (bacterial DnaK, with cofactors DnaJ/GrpE) binds exposed hydrophobic segments of nascent or non-native chains, preventing inter-molecular aggregation and assisting folding. The chaperonin GroEL–GroES forms a double-ring cage that encloses the substrate in an isolated chamber; ATP hydrolysis drives a conformational cycle that gives the polypeptide a folding attempt free from inter-molecular aggregation. The mitochondrial Hsp60–Hsp10 system is homologous.

Recognition: Hartl and Horwich shared the 2011 Lasker Basic Medical Research Award; Hartl received the 2020 Breakthrough Prize in Life Sciences for discovering the functions of molecular chaperones in mediating protein folding and preventing protein aggregation. As of this repository, this chaperone-folding-machinery direction has not been awarded a Nobel Prize in Chemistry or in Physiology or Medicine.

## Proposition

Core open question: can one predict, from the polypeptide sequence, the co-translational context and the intracellular composition, the folding pathway, the dependence on a particular chaperone system (Hsp70 or chaperonin), and the conditions under which a polypeptide enters aggregation or is cleared by the quality-control network?

Plain statement: given a nascent or denatured polypeptide, is there a general rule predicting which chaperones it will bind, which ATP-dependent conformational cycles it will undergo, and whether it can reach the native state in the crowded intracellular environment — without having to test each case experimentally in the cell?

Formal target (matching the open-proposition stub in Topic.lean): denote candidateStatement as the existence of a generalizable rule mapping sequence and intracellular context to the outcome of chaperone-assisted folding. At present only a qualitative mechanistic picture, partial kinetic models and in-vitro reconstitutions exist; a complete, extrapolable quantitative rule has not been established, so the proposition is marked as an open goal.

## Expected Contribution

- Theoretical: connect polypeptide folding thermodynamics, intracellular macromolecular crowding and ATP-driven conformational cycles, explaining how proteins reach the native state in a complex cellular environment rather than in dilute solution.
- Applied: provide a mechanistic basis for recombinant protein refolding and production, chaperone-assisted folding preparations, and intervention directions for misfolding-related disease; any therapy still requires independent clinical validation.
- Methodological: folding-pathway and substrate-selectivity rules can be combined with computational structure prediction, single-molecule observation and high-throughput in-vivo experiments to narrow the gap between foldability in vitro and foldability in the cell.

## Limits and Risks

- Evidence strength: intracellular folding is highly crowded and involves co-translational folding, stepwise folding of multi-domain proteins, and cofactor/ligand/membrane binding; in-vitro reconstitution systems differ from the real cellular environment, and quantitative extrapolation must be cautious.
- Open problems: chaperone substrate selectivity, the kinetics of binding and release, and the division of labor and handoff among chaperone systems are not fully closed; qualitative mechanisms must not be presented as universal quantitative laws.
- Disease links: misfolding and aggregation are associated with neurodegenerative and other diseases, but the causal role and intervention window of chaperone systems in specific conditions remain unresolved; this is not written as an established clinical conclusion.
- This repository does not treat any drug, process or product as a validated conclusion; application context is directional only.

## References

1. Lasker Foundation, 2011 Basic Medical Research Award: Chaperone-assisted protein folding (Hartl and Horwich; lists the 1989/1992 milestone papers): https://laskerfoundation.org/winners/chaperone-assisted-protein-folding/
2. Breakthrough Prize 2020, F. Ulrich Hartl (chaperone-mediated folding and anti-aggregation): https://breakthroughprize.org/Laureates/2/L3865
3. Ostermann, Horwich, Neupert, Hartl (1989), Protein folding in mitochondria requires complex formation with hsp60 and ATP hydrolysis, Nature 341, 125–130, DOI 10.1038/341125a0: https://www.nature.com/articles/341125a0
4. Cheng, Hallberg, Horwich (1989), Mitochondrial heat-shock protein hsp60 is essential for assembly of proteins imported into yeast mitochondria, Nature 337, 620–625, DOI 10.1038/337620a0: https://www.nature.com/articles/337620a0
5. Hartl, F. U. (2011), Chaperone-assisted protein folding: the path to discovery from a personal perspective, Nature Medicine 17, 1206–1210: https://www.nature.com/articles/nm.2467
6. Molecular Mechanism of Protein Folding in the Cell (review of the Hsp70 and GroEL–GroES systems), Cell, 2011: https://www.cell.com/fulltext/S0092-8674(11)01011-7

## Repository Structure

- README.md: Chinese summary.
- README.en.md: English summary, section-aligned with the Chinese version.
- Topic.lean: Lean 4 open-proposition stub under namespace NobelDaily.
- lakefile.toml: Lake configuration; defaultTargets and lean_lib named NobelDaily.
- lean-toolchain: pinned Lean 4 toolchain version.
- .gitignore: ignores build artifacts and the manifest file.
- CHANGELOG.md: bilingual version history.

## Production and Application Context (directional)

- Research/refolding route: after recombinant expression in inclusion bodies, proteins are denatured and can be refolded in redox buffers with chaperones or folding helpers; chaperone systems are introduced as tools in refolding mixtures, and conditions must be optimized experimentally.
- Application directions: recombinant protein and enzyme production, protein quality control in biopharmaceuticals, and mechanistic research and intervention exploration for misfolding-related disease; this does not represent an approved or clinically validated therapy.

## Honesty Boundary

- Candidate selection based on public research visibility, impact and existing milestones is a topic judgement; it is not a prize prediction and does not claim original research output from this repository.
- The cloud runtime has no Lean toolchain or Mathlib cache, so lake build is not guaranteed to pass; the sorry in Topic.lean marks an open goal and does not represent a completed proof.
- This repository does not store or commit any credentials, tokens or passwords.

## License

Apache-2.0. See the license statement in the repository; literature and third-party materials remain the copyright of their respective owners.
