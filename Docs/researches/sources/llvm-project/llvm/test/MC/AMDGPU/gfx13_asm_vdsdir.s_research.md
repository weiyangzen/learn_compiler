# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vdsdir.s

Source group: `group-006858-fce6a51916c0`
Grouped report: `Docs/researches/groups/group-006858-fce6a51916c0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vdsdir.s`
Purpose: MC test for the compact GFX13 direct LDS/parameter-load instruction family, covering encoding of wait-state control bits and attribute addressing.

- Configuration uses `llvm-mc` on `gfx1310` with encode and round-trip disassembly checks.
- Important symbols are `ds_direct_load` and `ds_param_load`, with modifiers `wait_va_vdst:<n>` and `wait_vm_vsrc:<0|1>`. `ds_param_load` also encodes attribute selectors like `attr0.x` and `attr32.w`.
- Dependencies are the AMDGPU parser/printer for these special opcodes and attribute-token parsing.
- Integration role: this file checks a small but encoding-sensitive instruction class whose semantics are largely in modifier fields, not variable opcode families. It guards bit placement for wait controls and attribute indexing.
- Risks: coverage is intentionally minimal; only a few register numbers, two attribute endpoints, and the binary `wait_vm_vsrc` domain are exercised. Off-by-one mistakes in intermediate attribute lanes or unsupported wait values elsewhere would not be caught here.
- Study notes: the disassembler always prints both wait modifiers, defaulting omitted fields to `wait_va_vdst:0 wait_vm_vsrc:0`. The second byte in `ds_param_load` carries packed attribute/channel information, visible from `attr0.x` vs `attr32.w`.
