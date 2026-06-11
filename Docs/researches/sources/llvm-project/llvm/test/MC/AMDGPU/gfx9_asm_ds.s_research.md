# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_ds.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_ds.s`
- Purpose: exhaustive MC encoding coverage for `gfx900` DS/LDS instructions, including arithmetic atomics, comparisons, GWS ops, permutes/swizzles, multi-dword read/write forms, sign/zero-extending loads, and return variants.
- Important symbols/configuration: `RUN` uses `llvm-mc ... -mcpu=gfx900 -show-encoding`; repeated patterns validate defaulted `offset:0`, max offsets, `gds` bit toggling, boundary registers (`v255`, tuples like `v[254:255]`), tuple widths, and special offset subfields (`offset0/offset1`, swizzle syntax).
- Dependencies/integration: this is tightly coupled to AMDGPU DS opcode tables, operand printers/parsers, tuple register validation, and binary encoding layout; it also documents canonical pretty-printing by showing when omitted operands are normalized.
- Risks/study notes: the file is effectively an ABI-level golden corpus for DS encodings; any backend re-numbering, pretty-printer normalization change, or register-tuple rule change will create large diffs, so debugging should start by grouping failures by opcode family rather than by line count.
