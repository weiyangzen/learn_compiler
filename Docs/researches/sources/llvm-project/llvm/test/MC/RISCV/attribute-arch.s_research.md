# Research: sources/llvm-project/llvm/test/MC/RISCV/attribute-arch.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-arch.s`
Purpose: very large normalization test for RISC-V `.attribute arch` strings, covering base ISAs, standard extensions, vector subsets, crypto families, vendor/custom extensions, supervisor/machine extensions, and dependency expansion. Important configuration is entirely in dozens of attribute strings; output proves canonical ordering, version defaults, and implied dependencies like `zmmul`, `zca`, `zve*`, `zvl*`, or crypto subextensions. Integration role: this is the main parser/normalizer spec for RISC-V architecture attributes. Risk/study note: it is comprehensive but brittle; use it as a reference for canonical spellings and implication rules rather than a minimal example.
