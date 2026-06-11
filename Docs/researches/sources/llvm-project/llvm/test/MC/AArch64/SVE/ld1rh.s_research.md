# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rh.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rh.s`
Purpose: positive encode/decode tests for `ld1rh` into `.h/.s/.d` vector elements with immediate offsets up to `#126`. Important symbols: width-dependent encodings and shared harness. Integration role: regression guard for replicated halfword scalar loads and widening behavior. Risks/study notes: printer canonicalization again uses `{ zN.T }` form.
