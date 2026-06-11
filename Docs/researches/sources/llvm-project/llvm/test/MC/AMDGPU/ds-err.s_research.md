# Research: sources/llvm-project/llvm/test/MC/AMDGPU/ds-err.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/ds-err.s`
Purpose: negative parser/validator coverage for DS instructions, especially `ds_swizzle_b32` macros and `ds_write2_b32` offset operands. Important configuration includes malformed `offset:` syntax, invalid swizzle mode names, bad mask strings, non-power-of-two group sizes, out-of-range lane IDs, and duplicate/overflow `offset0/offset1`. Dependencies are the DS swizzle macro parser, integer range checks, and exact diagnostic strings. Integration role: protects the frontend that translates user-facing swizzle syntax into packed DS immediates. Risks/study notes: a large share of assembler UX for DS swizzle is encoded here; changes to macro spelling rules will ripple through many checks.
