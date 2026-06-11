# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sopk.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopk.s`
- Purpose: Broad positive coverage for `SOPK` encodings, `getreg/setreg` hardware-register operands, `hwreg` aliases, expressions, and newer scalar control-flow instructions.
- Important symbols/config: Prefixes `SICI`, `VI9`, `GFX9`, `GFX10`, `GFX11` capture opcode movement across generations; tests include canonicalization from raw integers to symbolic `hwreg(...)` names.
- Dependencies: `llvm-mc`, `FileCheck`, target-specific hardware-register tables, expression folding, and operand printers.
- Integration role: Serves as the main executable spec for scalar immediate encoding and hardware-register operand semantics, including evolving meanings of register IDs `15..25`.
- Risks: Same raw `hwreg(N)` can print differently by GPU family; tests rely on canonical pretty-printing as much as bytes, so formatter changes are breaking.
- Study notes: Pay attention to `HW_REG_*` remapping on `GFX9/GFX10/GFX11`, plus `s_call_b64` and `s_endpgm_ordered_ps_done` which expose newer control-flow features.
