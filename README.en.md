# XFEL Serial Femtosecond Crystallography (SFX)

- Date: 2026-12-07 19:09 (Asia/Shanghai)
- Field: Chemistry (structural-biology method)
- Status: Open — formal statement, NOT proved

## Background

Conventional X-ray crystallography requires a single crystal large enough to withstand the X-ray dose before radiation damage sets in; hard-to-crystallize samples such as membrane proteins have long been limited by this requirement. An X-ray free-electron laser (XFEL, such as SLAC's LCLS) produces extremely bright, femtosecond hard-X-ray pulses. In serial femtosecond crystallography, a fully hydrated stream of nano- or microcrystals crosses the beam one by one; each crystal yields a single diffraction snapshot, and tens of thousands of patterns are indexed and merged into a three-dimensional data set.

The core principle is diffraction before destruction: the pulse is shorter than the timescale of most radiation-damage processes, so a diffraction signal is recorded before the sample is destroyed by Coulomb explosion or electronic damage. Structures can be determined at room temperature under near-physiological conditions, and reaction intermediates can be captured through pump schemes such as mix-and-inject.

### Milestone evidence

- Chapman, H. N.; Fromme, P.; Barty, A.; White, T. A.; Kirian, R. A.; Aquila, A.; Hunter, M. S.; Schulz, J.; DePonte, D. P.; Weierstall, U.; … Neutze, R.; … Spence, J. C. H. et al., Femtosecond X-ray protein nanocrystallography, Nature 470:73–77 (2011), DOI 10.1038/nature09750: at LCLS, more than three million diffraction patterns were collected from photosystem I nanocrystals (about 200 nm–2 μm) and assembled into a three-dimensional data set.
- Boutet, S. et al., High-Resolution Protein Structure Determination by Serial Femtosecond Crystallography, Science 337(6092):362–364 (2012), DOI 10.1126/science.1217737: high-resolution structure of lysozyme microcrystals, in agreement with synchrotron data.

### Key researchers and institutions

- Henry N. Chapman: founding director of the Center for Free-Electron Laser Science at DESY, Hamburg; 2015 Gottfried Wilhelm Leibniz Prize (DFG); elected Fellow of the Royal Society in 2020; shared the 2021 Gregori Aminoff Prize of the Royal Swedish Academy of Sciences with Janos Hajdu and John C. H. Spence.
- Petra Fromme: Regents Professor at Arizona State University (ASU), director of the Biodesign Center for Applied Structural Discovery, and scientific director of the NSF BioXFEL Science and Technology Center; 2021 Protein Society Anfinsen Award.
- Richard Neutze: professor at the Department of Chemistry and Molecular Biology, University of Gothenburg (formerly Chalmers University of Technology); theoretically established the feasibility of diffraction before destruction; died in May 2026.
- John C. H. Spence: ASU, scientific director of BioXFEL; died in 2021; shared the 2021 Aminoff Prize with Hajdu and Chapman.
- Janos Hajdu: Uppsala University; co-recipient of the 2021 Aminoff Prize.

As of this repository's creation, the SFX/XFEL structural-biology method has not yet received the Nobel Prize in Chemistry; the 2017 cryo-electron microscopy prize and the 2024 protein-structure-prediction AI prize belong to different technical routes.

## Proposition

Open goal: formalize the principle that a femtosecond pulse records a usable diffraction snapshot before radiation damage destroys the nanocrystal as a testable statement relating the surviving diffraction window to pulse duration, dose rate and damage kinetics, and record it as an open stub in Lean 4. This repository provides only a formal placeholder; it contains no completed proof.

## Expected Contribution

- Provide a room-temperature structure-determination route for hard-to-crystallize membrane proteins, GPCRs, photosynthetic and respiratory complexes, and time-resolved reaction intermediates, supporting drug-target structures and molecular-mechanism studies.
- Time-resolved SFX (mix-and-inject, pump-probe) can record molecular movies of dynamic processes such as enzyme catalysis and ligand binding.

## Limits and Risks

- SFX depends on large XFEL facilities; beam time is scarce, data volumes are large, and pattern indexing and phasing remain challenging. Nanocrystal growth and sample delivery (microjet, fixed-target film) background noise affect resolution.
- The assignment and kinetic interpretation of room-temperature structures and time-resolved intermediates still require cross-validation by experiment and computation; this topic does not present any structural conclusion as an established result.
- Formalization of the open proposition is unfinished; the cloud runtime has no Lean toolchain or Mathlib cache, so a successful lake build is not guaranteed.

## References

- Chapman et al., Femtosecond X-ray protein nanocrystallography, Nature 470:73–77 (2011): https://www.nature.com/articles/nature09750 ; https://doi.org/10.1038/nature09750
- Boutet et al., High-Resolution Protein Structure Determination by Serial Femtosecond Crystallography, Science 337:362–364 (2012): https://www.science.org/doi/abs/10.1126/science.1217737 ; full text PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC3788707/
- IUCr obituary of John C. H. Spence (2021 Aminoff Prize and BioXFEL history): https://journals.iucr.org/m/issues/2021/05/00/me6143/
- IUCr 2015 Leibniz Prize for DESY scientist Henry Chapman: http://journals.iucr.org/s/issues/2015/01/00/me0561/
- ASU Biodesign CXFEL / Petra Fromme: https://biodesign.asu.edu/cxfel/research/
- BioXFEL — Petra Fromme: https://bioxfel.org/content/article/63
- Göteborgs universitet, In memoriam Richard Neutze: https://www.gu.se/kemi-molekylarbiologi/in-memoriam-richard-neutze

## Repository Structure

- README.md: Chinese summary (this file's Chinese counterpart)
- README.en.md: English summary, aligned section by section with the Chinese README
- Topic.lean: Lean 4 open-proposition stub (namespace NobelDaily)
- lakefile.toml: Lean project configuration; the lean_lib is named NobelDaily
- lean-toolchain: leanprover/lean4:v4.37.0-rc1
- .gitignore: ignores .lake, *.olean, *.ilean, lake-manifest.json, .lakebuild
- CHANGELOG.md: version history (bilingual Chinese and English)

## Honesty Boundary

- The Nobel-worthy framing is a topic selection based on public research visibility, impact and established milestones; it is not a prize prediction and does not represent original research results.
- The cloud runtime has no Lean toolchain or Mathlib cache, so a successful lake build is not guaranteed; the sorry in Topic.lean does not represent a completed proof.
- This repository does not store or commit any credentials, tokens or passwords.

## License

Apache-2.0 License.
