# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1w.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1w.s`
Purpose: positive encode/decode coverage for `ldnt1w` in shorthand and braced spellings with `.s/.d` destinations and optional scalar offsets. Integration role is full syntax coverage for the non-temporal word-load family, with SVE2-only gating. Study note: the file is a near-template sibling of `ldnt1h.s` and `ldnt1b.s`, useful for comparing opcode layout.
