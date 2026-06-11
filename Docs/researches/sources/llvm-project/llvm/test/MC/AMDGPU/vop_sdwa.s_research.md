# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop_sdwa.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop_sdwa.s`
- Purpose/config: exhaustive MC regression for AMDGPU SDWA VOP parsing/encoding using `llvm-mc` and `FileCheck` across SI/CI/VI/GFX9 via prefixes such as `GFX89`, `NOSICI`, `NOVI`, `NOGFX9`, and `NOVI`.
- Key coverage/integration/risk: exercises SDWA operand selectors (`dst_sel`, `src*_sel`, `dst_unused`), modifiers (`abs`, `neg`, `sext`), inline constants, scalar-register use, carry-out forms, OMod/clamp, literal rejection, and register-size validation; this is a high-surface integration test for assembler legality rules where architecture-specific defaults and constant-bus restrictions are easy regression points.
