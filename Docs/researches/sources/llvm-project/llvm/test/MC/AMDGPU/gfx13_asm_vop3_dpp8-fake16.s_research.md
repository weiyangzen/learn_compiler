# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_dpp8-fake16.s

Source group: `group-006865-480320dcb46c`
Grouped report: `Docs/researches/groups/group-006865-480320dcb46c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_dpp8-fake16.s`

This is an LLVM MC regression test for `gfx1310` AMDGPU assembly/disassembly of VOP3 `dpp8` instructions when `-real-true16` is disabled. The file is auto-generated (`update_mc_test_checks.py`) and validates both successful encodings and expected parser failures for a very large cross-section of “fake16” instruction spellings.

Key configuration is in the `RUN:` lines:
- `llvm-mc -triple=amdgcn -mcpu=gfx1310` drives assembly/disassembly.
- Both `+wavefrontsize32` and `+wavefrontsize64` are tested.
- `-real-true16` is always set, so this file specifically targets the non-true16 path.
- `FileCheck` prefixes split expectations into `GFX13`, `W32`, `W64`, `W32-ERR`, and `W64-ERR`.
- Round-trip coverage is included via `%extract-encodings | llvm-mc ... -disassemble`.

Important visible symbols/features:
- Operand modifiers and control fields: `dpp8:[...]`, `fi:0/1`, `op_sel:[...]`, `clamp`, `mul:2/4`, `div:2`, `byte_sel`, `bitop3`.
- Register/literal coverage is broad: vector regs, scalar regs, register pairs, `vcc[_lo/_hi]`, `exec[_lo/_hi]`, `ttmp`, `null`, `src_scc`, integer literals, and `0.5`.
- The file intentionally checks wave-size-sensitive operand legality, e.g. `v_add_co_u32_e64_dpp`, `v_sub_co_u32_e64_dpp`, `v_cndmask_b16_e64_dpp`, where scalar condition/carry operands differ between W32 and W64.
- Instruction families covered include arithmetic, bit ops, packed converts, min/max/med, SAD/MSAD, `fma`, `div_fixup`, cube ops, and several newer `minimum/maximum` style opcodes.

Dependencies and integration role:
- Depends on LLVM’s AMDGPU MC parser, encoder, disassembler, register name tables, literal encoding rules, and lit substitutions like `%extract-encodings`.
- Sits at the assembler/backend boundary: it does not test execution semantics, but it is a critical guardrail for opcode table changes, operand-class changes, and feature-gating in the AMDGPU backend.

Risks and maintenance notes:
- The file is extremely repetitive and generated; manual edits are likely to be lost or become inconsistent with regenerated checks.
- Because expectations are encoding-byte exact, even small backend bitfield changes will cause large diffs.
- Error checks rely on `[@LINE-2]` style location matching, so inserting/removing lines carelessly can break diagnostics.
- Coverage is syntactic/encoding-focused only; it won’t catch runtime semantic bugs.
- The highest-value study areas are the wave32 vs wave64 legality splits, the effect of `-real-true16`, and how modifiers like `fi`, `op_sel`, `mul/div`, and special scalar sources move bits in the encoded bytes.
