# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_nofp16.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_nofp16.s`
- Purpose: positive coverage for complex-number instructions that do not need `fullfp16`.
- Important symbols/configuration: uses only `+complxnum`; covers `s`/`d` vector forms and `s` by-element forms, with multiple rotations.
- Dependencies: `complxnum` feature alone must enable non-half-precision variants.
- Integration role: separates FP16 gating from the core complex-number extension and verifies encodings remain available without FP16.
- Risks: easy to conflate with the full feature file; half-precision instructions intentionally absent.
- Study notes: compare directly against `complex.s` to see which encodings are FP16-dependent.
