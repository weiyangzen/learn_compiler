# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_err.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_err.s`
- Purpose: negative test suite for `gfx950` operand validation and feature restrictions.
- Important symbols/configuration: `RUN` uses `not llvm-mc ... -filetype=null` and `FileCheck --implicit-check-not=error:`; failures cover invalid cache flags on `buffer_atomic_pk_add_bf16`, illegal register tuple sizes/types, unsupported modifiers like `clamp/div:2/mul:2` on many scale-convert ops, constant-bus violations, unsupported literals, and unsupported instructions such as `v_maximum_*`/`v_minimum_*`.
- Dependencies/integration: stresses assembler semantic validation rather than encoding, especially register class sizing, modifier legality, and opcode feature masks.
- Risks/study notes: this is the strongest guardrail against accepting malformed syntax; because diagnostics are column-sensitive, parser refactors can cause noisy failures even when behavior stays correct.
