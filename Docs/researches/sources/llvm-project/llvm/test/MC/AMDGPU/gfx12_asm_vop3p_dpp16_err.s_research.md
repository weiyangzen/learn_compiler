# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp16_err.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp16_err.s`
- Purpose: negative MC test for illegal operand classes when VOP3P dot-product instructions are used with DPP16 modifiers.
- Important configuration: `not llvm-mc ... -filetype=null` pipes stderr into FileCheck with `--implicit-check-not=error:` to ensure only expected diagnostics appear.
- Important symbols/patterns: rejected cases use SGPR or immediate operands in positions that apparently require VGPRs for DPP16 dot instructions.
- Dependencies: assembler diagnostic paths and stable source-location reporting.
- Integration role: complements the positive DPP16 suite by locking operand validation rules, not just encodings.
- Risks: narrow error surface; it checks operand-class rejection but not malformed DPP control syntax or illegal modifier combinations beyond these examples.
- Study notes: error columns are part of the contract here, so parser/tokenization changes can break the test even when semantic rejection still works.
