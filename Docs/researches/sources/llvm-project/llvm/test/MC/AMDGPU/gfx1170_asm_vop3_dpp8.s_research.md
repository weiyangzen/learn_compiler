# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_dpp8.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_dpp8.s`
Purpose: positive MC test for GFX1170 VOP3 DPP8 assembly/disassembly coverage. It exercises packed FP8/BF8 conversions, scalar-reduction variants, 3-operand numeric min/max/med instructions, and DPP8 lane permutations with exact byte encodings.

Important symbols/configuration: `RUN` lines assemble and round-trip disassemble with `llvm-mc`, `-mcpu=gfx1170`, and `-mattr=+real-true16`; `dpp8:[...]`, `byte_sel`, `fi`, `op_sel`, `clamp`, `mul`, and `div` are the key operand modifiers under test. Coverage includes VGPR/SGPR/special-register/immediate operand classes such as `vcc_*`, `exec_*`, `ttmp15`, `m0`, `null`, and `src_scc`.

Dependencies/integration: depends on the AMDGPU MC parser/printer/encoder tables, `FileCheck`, and `%extract-encodings`. It is a broad regression suite for DPP8 handling on VOP3 instructions, especially half-lane selection and mixed modifier packing.

Risks/study notes: the file is dense and mostly data-driven; the main risk is silent drift in printed canonical forms or bit placement for modifiers. One visible edge case is malformed source text near `v_maximum3_f16 ... -|v2.l| -|0.5|` where the checked output shows the intended comma-separated canonical form, so the test also implicitly checks parser normalization.
