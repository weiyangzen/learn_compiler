# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1030_err.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1030_err.s`
- Purpose: large negative test suite for `gfx1030`-`gfx1036`, covering unsupported instructions, malformed operands, invalid counters, and forbidden dot-product modifiers.
- Important symbols/config: it rejects many `ds_*_src2_*` opcodes, invalid BVH/image-MSAA operand shapes, unsupported `s_get_waveid_in_workgroup`, invalid `hwreg(HW_REG_XNACK_MASK)`, malformed `s_waitcnt_depctr` counters, forbidden `op_sel`/`op_sel_hi` on packed dot ops, and unsupported legacy arithmetic mnemonics.
- Integration/risk/study notes: this file is the primary guardrail against over-enabling RDNA2 assemblers. The biggest study value is the diagnostic surface itself: it shows which failures come from feature tables, which from operand validation, and which from named counter parsers.
