# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_aliases.s

Source group: `group-006761-b26fca5099f5`
Grouped report: `Docs/researches/groups/group-006761-b26fca5099f5_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_aliases.s`
- Purpose: real-true16 counterpart to the fake16 alias file, confirming alias mnemonics interact correctly with `.l` lane syntax and canonical disassembly under `+real-true16`.
- Important configuration: `-mattr=+real-true16`; `v*_f16` aliases are written with true16 operands like `v5.l, v1.l, v2.l, v3.l`.
- Important symbols: same alias families as the fake16 file, plus true16-specific canonicalization for DPP forms such as `v_minmax_f16_e64_dpp -> v_minmax_num_f16_e64_dpp`.
- Dependencies and integration role: validates the overlap between alias parsing and true16 operand parsing. It complements the larger VOP3 true16 file by checking that alternative user spellings still land on the canonical opcode/printer paths.
- Risks/study notes: alias handling plus lane qualifiers is a likely ambiguity point. This file is useful when debugging parser precedence or printer normalization, because it isolates naming/syntax from the broader operand-matrix coverage.
