# Research: sources/llvm-project/llvm/test/MC/AMDGPU/flat-gfx9.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/flat-gfx9.s`
Purpose: GFX9 vs VI flat memory comparison, with offset support only on GFX9 and D16 forms unavailable on VI. Important symbols are flat loads/stores/atomics, accepted `inst_offset` aliasing, `glc` requirements for compare-swap, and operand rejection for extra address operands. Dependencies are generation-gated flat offset parsing, cache-modifier rules, and opcode encoders for GFX9/VI. Integration role: captures the feature step from VI to GFX9 in flat addressing and D16 memory ops. Risks/study notes: one checked line for `flat_store_short_d16_hi` appears truncated in the prompt’s encoding comment; the intent is still clearly a positive encoding check.
