# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex.s`
- Purpose: positive encoding coverage for complex-number AdvSIMD instructions `fcmla` and `fcadd`, including by-element forms.
- Important symbols/configuration: accepted under `+complxnum,+fullfp16` or `+v8.3a,+fullfp16`; covers `h/s/d` vector widths, rotations `0/90/180/270`, and lane-indexed forms.
- Dependencies: feature bits `complxnum`/`fcma` and `fullfp16`; immediate rotation validator; lane-range validator by element width.
- Integration role: catches opcode selection across width/rotation combinations and architecture-vs-feature equivalence.
- Risks: many near-duplicate lines make review difficult; by-element encodings are especially easy to regress.
- Study notes: half-precision forms require `fullfp16`, while single/double precision forms appear again in the no-fp16 variant.
