# High-entropy alloys: multi-principal near-equiatomic solid-solution design, configurational-entropy stabilization and strong-ductile structural materials

- Date (Asia/Shanghai): 2026-12-05 08:08
- Field: Chemistry (materials chemistry / alloy design)
- Status: Open — formal statement, NOT proved

## 1. Background

Conventional alloys are usually built on one principal element as a matrix, with small additions of other elements to improve properties (for example steel, based on iron with carbon and chromium). High-entropy alloys (HEAs) take the opposite design route: five or more principal elements are mixed in equiatomic or near-equiatomic proportions, with atoms of each element randomly occupying sites on a topologically ordered lattice, tending to form a simple single-phase solid solution (fcc, bcc, or hcp) rather than multiple brittle intermetallic compounds.

The core intuition is that mixing several principal elements raises the configurational entropy of mixing, which thermodynamically helps stabilize the disordered solid-solution phase. Severe lattice distortion, sluggish diffusion among the elements, and multi-element synergy (often summarized as high-entropy, lattice-distortion, sluggish-diffusion and cocktail effects) jointly influence strength, toughness, wear and corrosion resistance, and microstructural stability. The representative Cantor alloy CrMnFeCoNi is an equiatomic single-phase fcc solid solution and one of the most widely studied HEA systems.

## 2. Proposition (open goal)

This repository records the direction as an open proposition, not a completed proof:

- Whether the vast multi-principal composition space can be explored through configurational entropy and element matching to stabilize a simple single-phase solid solution while avoiding brittle precipitates;
- Whether high strength and high ductility, together with fracture toughness, can be combined in the same alloy, reconciling strength and toughness, which traditionally trade off against each other;
- Whether such materials can be scaled from laboratory small samples to large engineering components and remain stable over long service lives under cryogenic, high-temperature, wear, corrosion, or irradiation conditions.

The formal statement is in `Topic.lean`: `candidateStatement` is the open goal, and `theorem candidate` is a placeholder using `sorry`; it does not represent a completed proof.

## 3. Key milestones and verified facts

- In 2004, Jien-Wei Yeh (National Tsing Hua University, Taiwan) and co-authors published “Nanostructured high-entropy alloys with multiple principal elements: novel alloy design concepts and outcomes” in Advanced Engineering Materials 6(5): 299–303, systematically laying out the design concept and experimental results for multi-principal HEAs; Yeh is regarded as one of the main originators of the term high-entropy alloy and the configurational-entropy stabilization idea.
- In 2004, Yeh et al. published “Formation of Simple Crystal Structures in Cu-Co-Ni-Cr-Al-Fe-Ti-V Alloys with Multiprincipal Metallic Elements” in Metallurgical and Materials Transactions A 35: 2533–2536, preparing four multi-principal alloys by casting, splat quenching and sputtering and observing simple fcc/bcc solid solutions.
- In 2004, Brian Cantor (University of Oxford) and co-authors published “Microstructural development in equiatomic multicomponent alloys” in Materials Science and Engineering A 375–377: 213–218, independently proposing the equiatomic multi-principal alloy concept; its CrMnFeCoNi alloy became known as the Cantor alloy.
- Mechanical characterization: the single-phase fcc CrMnFeCoNi alloy has a tensile strength around 1 GPa, elongation around 60–70%, and a fracture toughness KJIc above 200 MPa√m; in situ transmission electron microscopy studies attribute its strength-toughness synergy to coordinated mechanisms including Shockley partial dislocation motion, stacking-fault interactions, and nanoscale crack-tip bridging.
- Cryogenic performance: Gludovatz, Ritchie and co-workers (Lawrence Berkeley National Laboratory / University of California, Berkeley) reported in Nature Communications 7, 10602 (2016) that the ternary CrCoNi medium-entropy alloy shows exceptional damage tolerance at liquid-nitrogen temperature (77 K), with strength and toughness rising together as temperature drops; the work also indicates that the nature of the element match matters more than the number of principal elements.
- Review: Ritchie et al. published “High-entropy alloys” in Nature Reviews Materials 4: 586–598 (2019), covering alloy design, microstructure and mechanical behavior of the field.

Note: the dates, people, institutions, papers and property figures above are drawn from the public references below. This repository did not find records of a Nobel Prize, Breakthrough Prize, or citation-laureate award dedicated to the high-entropy alloy direction, so no such attribution is claimed. The 2011 Nobel Chemistry Prize to Daniel Shechtman for quasicrystals is a distinct research direction and should not be equated with HEAs.

## 4. Expected contribution, application scenarios and production processes

### Expected contribution

- Open up a large composition space outside the traditional principal-to-secondary-element framework, providing a new system for high-throughput experiments and computational alloy design.
- Offer a multi-mechanism strengthening-and-toughening route for the structural-materials problem in which high strength and high toughness are hard to combine.
- Extend the design paradigm to other multi-principal materials such as high-entropy ceramics, oxides and nitrides.

### Application scenarios

- Cryogenic engineering: candidate materials for liquid-nitrogen/liquid-hydrogen storage and transport, deep-space and cryogenic structural components (CrMnFeCoNi and CrCoNi systems retain excellent toughness at low temperature).
- Aerospace and energy equipment: high-temperature and load-bearing structures, wear- and corrosion-resistant components.
- Candidate nuclear structural materials: irradiation resistance is one reason multi-principal solid solutions attract attention, although long-term service data are still accumulating.

### Production process points

- Melting and casting: vacuum arc melting or induction melting, with repeated remelting to control compositional homogeneity and remove inclusions.
- Powder metallurgy: mechanical alloying to produce powder, followed by sintering or consolidation.
- Additive manufacturing: directed energy deposition and selective laser melting for tailored composition and near-net shaping.
- Post-processing: hot rolling/forging and annealing, aging heat treatment to control grain size, precipitates and dislocation configurations.

## 5. Limits and risks

- The composition space is enormous; whether a single-phase solid solution is stable or brittle phases precipitate depends strongly on element matching and thermal history, requiring high-throughput experiments and computational screening.
- Elements such as Co and Ni carry cost and supply constraints; large ingots face elemental segregation and microstructural inhomogeneity.
- High-temperature creep, long-term fatigue and industrial service data are still accumulating; some outstanding properties come from small samples, and retention after scaling remains to be verified.
- Higher entropy is not intrinsically better: existing research suggests element matching and local chemical ordering matter more than the number of principal elements; material potential cannot be judged simply by counting elements.

## 6. References

- Yeh J.-W. et al., Nanostructured high-entropy alloys with multiple principal elements: novel alloy design concepts and outcomes, Advanced Engineering Materials 6(5): 299–303 (2004): https://doi.org/10.1002/adem.200300567
- Cantor B. et al., Microstructural development in equiatomic multicomponent alloys, Materials Science and Engineering A 375–377: 213–218 (2004) (cited in review): https://www.nature.com/articles/d41586-021-01788-0
- Yeh J.-W. et al., Formation of simple crystal structures in Cu-Co-Ni-Cr-Al-Fe-Ti-V alloys with multiprincipal metallic elements, Metallurgical and Materials Transactions A 35: 2533–2536 (2004): https://core.ac.uk/download/pdf/61707704.pdf
- Stepanov et al., Nanoscale origins of the damage tolerance of the high-entropy alloy CrMnFeCoNi, Nature Communications 6, 10143 (2015): https://www.nature.com/articles/ncomms10143
- Gludovatz et al., Exceptional damage-tolerance of a medium-entropy alloy CrCoNi at cryogenic temperatures, Nature Communications 7, 10602 (2016): https://www.nature.com/articles/ncomms10602
- Ritchie et al., High-entropy alloys, Nature Reviews Materials 4: 586–598 (2019): https://www2.lbl.gov/ritchie/Library/PDF/2019_HEAs%20NatRevMatls-2019.pdf
- High-entropy alloys expand their range, Nature (2021): https://www.nature.com/articles/d41586-021-01788-0

## 7. Repository structure

- `README.md`: Chinese abstract.
- `README.en.md`: English version aligned section by section with the Chinese file.
- `Topic.lean`: Lean 4 open-proposition stub (namespace `NobelDaily`).
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`.
- `lean-toolchain`: pinned Lean 4 toolchain version.
- `.gitignore`: ignores build artifacts and manifest files.
- `CHANGELOG.md`: bilingual change log (Chinese and English).

## 8. Honesty boundaries

- The “candidate for an award” framing is a selection judgment based on public research visibility, influence and existing milestones (papers, experiments and characterization); it is not a prediction of a Nobel Prize, nor an original research conclusion produced by this repository.
- This repository compiles public materials; priority and parallel publications are not ranked or adjudicated, and no living scholar is named as a certain laureate.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; `lake build` is not guaranteed to pass. `sorry` only marks an open goal and does not mean a proof is complete.
- This repository does not store or commit any credentials, tokens, or passwords.

## 9. License

The content of this repository is released under the Apache-2.0 license.
