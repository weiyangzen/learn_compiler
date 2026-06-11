# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_exp.s

Source group: `group-006874-f5e8cb828bf3`
Grouped report: `Docs/researches/groups/group-006874-f5e8cb828bf3_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_exp.s`
Purpose: encoding regression test for GFX7 `exp` export instructions.

Important symbols/configuration:
- `RUN: llvm-mc -triple=amdgcn -mcpu=bonaire -show-encoding %s | FileCheck %s`
- Targets covered: `mrt0`, `mrtz`, `null`, `param0`, `pos0`.
- Source-channel combinations systematically vary `off` vs `v0` across all four export lanes.
- Modifiers tested: `compr`, `done`, `vm`.
- Register edge coverage includes `v255` in each source position.

Dependencies:
- LLVM AMDGPU export instruction parser/encoder and `FileCheck`.

Integration role:
- Verifies channel-enable mask encoding from `off` operands.
- Verifies target selection bits and modifier bits for export packets.
- Protects canonical printer output like `exp mrt0, ...` formatting.

Risks:
- Coverage is focused on one GPU target and a small register set; it does not explore invalid target names or illegal modifier combinations.
- Because every source is mostly `v0`, operand-field bugs involving arbitrary registers could be missed unless covered elsewhere.

Study notes:
- The low nibble of the first byte tracks which channels are enabled by replacing `off` with a register.
- `compr`, `done`, and `vm` each toggle distinct control bits without changing operand placement.
- Different export targets move bits in the first or second byte while keeping the general packet structure stable.
