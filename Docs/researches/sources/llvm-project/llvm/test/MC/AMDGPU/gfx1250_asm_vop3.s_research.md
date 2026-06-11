# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3.s

Source group: `group-006807-2d071a2f4db9`
Grouped report: `Docs/researches/groups/group-006807-2d071a2f4db9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3.s`
Purpose: the same broad gfx1250 VOP3 encoding coverage as the fake16 file, but in `-mattr=+real-true16` mode. It validates the real true16 surface syntax and its printed encodings.

Important symbols/configuration: the `RUN` line switches only the attribute flag to `+real-true16`. The visible syntax difference is central: 16-bit operands/results use `.l` and `.h` selectors such as `v5.l`, `v5.h`, `v2.h`, rather than fake16’s plain registers. `op_sel` still appears where needed, but many half-lane choices are expressed directly in operands.

Dependencies: same assembler/FileCheck/backend dependencies as the fake16 variant, plus parser support for true16 register-lane syntax.

Integration role: pairs with the fake16 file to verify that gfx1250 instructions encode correctly under both frontend syntaxes. This matters for the same instruction families, especially packed 16-bit and fp8/bf8 conversion instructions where true16 spelling changes operand parsing.

Risks: large duplicated coverage means drift between fake16 and real-true16 cases is possible. The file mainly proves accepted spellings and encodings, not semantic behavior or negative diagnostics.

Study notes: compare one-for-one with the fake16 file. The most useful distinction is how `.l/.h` spelling maps to the same encodings that fake16 reached via `op_sel`.
