# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx12.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx12.s`
- Purpose: gfx12 symbolic-expression round-trip test.
- Important symbols/config: includes `.amdhsa_inst_pref_size defined_value+6` and `.amdhsa_round_robin_scheduling defined_boolean`, reflecting newer gfx12 descriptor fields.
- Dependencies: gfx12 descriptor layout, symbolic evaluator, fixups, and printer.
- Integration role: confirms symbolic support for new gfx12-only fields while preserving the same “defined later” vs “already defined” behavior pattern.
- Risks/study notes: printed algebra differs from gfx11 because some bits moved; byte dumps help confirm final ABI encoding, not just printed math.
