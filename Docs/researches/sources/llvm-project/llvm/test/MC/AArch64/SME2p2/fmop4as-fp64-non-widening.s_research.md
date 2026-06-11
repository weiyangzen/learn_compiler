# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp64-non-widening.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/fmop4as-fp64-non-widening.s`
- Purpose: positive encode/decode test for FP64 non-widening `fmop4a`/`fmop4s`.
- Key symbols/config: covers `za?.d` destinations, single/list permutations, exact encoding bytes, and missing-feature diagnostics that mention `sme-f64f64`.
- Integration role: top-width floating MOP4 coverage in the MC suite.
- Risks/study notes: compare with integer 64-bit `smop4*`/`sumop4*` files to separate floating and integer opcode bands.
