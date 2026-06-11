# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx908_err_pos.s

Source group: `group-006885-5ae6e486b7f7`
Grouped report: `Docs/researches/groups/group-006885-5ae6e486b7f7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx908_err_pos.s`
- Purpose: caret-position test for a handful of GFX908-specific operand-validation errors.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx908 ... | FileCheck %s --strict-whitespace`; exact caret alignment is part of the expected output.
- Important symbols/cases: inline constant forbidden for MFMA source 3, invalid `neg_hi`, invalid `neg_lo`, invalid `op_sel_hi`, and illegal scalar special-register source to `v_accvgpr_write`.
- Dependencies: `llvm-mc` diagnostic emitter and FileCheck whitespace matching; semantics come from MFMA, dot-op, and accvgpr operand validators.
- Integration role: verifies high-quality diagnostics for new matrix/accumulator instruction forms where operand classes are subtle.
- Risks: brittle to column shifts and wording changes; only a few representative failures are pinned, not the full modifier space.
- Study notes: compared with `gfx908_err.s`, this file is about diagnostic precision, not policy breadth.
