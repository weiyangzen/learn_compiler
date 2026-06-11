# Research: sources/llvm-project/llvm/test/MC/X86/FMA-64.s

Source group: `group-006953-8ca9a201aa5f`
Grouped report: `Docs/researches/groups/group-006953-8ca9a201aa5f_research.md`

## `sources/llvm-project/llvm/test/MC/X86/FMA-64.s`
Purpose: exhaustive MC encoding regression for x86-64 FMA-family instructions under `llvm-mc --show-encoding`, checked with `FileCheck`.

Important symbols/configuration: the only harness config is `-triple x86_64-unknown-unknown`. The file covers `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, and `vfnmsub*`, across `132/213/231` operand orderings, `pd/ps/sd/ss` element types, and both `xmm` and `ymm` forms. It systematically varies registers (`xmm/ymm6/7/9/15`) and addressing modes: absolute disp32, base only, base+index, base+index*4, no displacement, `disp8` `±64`, and negative indexed displacements.

Dependencies: depends on LLVM’s X86 MC assembler/parser/encoder, VEX encoding logic, pretty-printing of canonical assembly text, and `FileCheck` string matching.

Integration role: this is a dense conformance matrix for binary-tooling correctness. It protects opcode selection, VEX prefix fields, register-extension bits, vector-length bits, scalar vs packed opcode choice, and ModRM/SIB/displacement encoding in 64-bit mode.

Risks: the file is extremely repetitive and likely generator-produced; manual edits are high-risk because one missed opcode byte or one wrong VEX prefix field silently narrows coverage. Because it checks printed mnemonic plus raw bytes, any intended canonicalization change can require broad churn.

Study notes: read it as a grid, not as individual cases. The opcode byte changes track operation family/order (`0x98/0xa8/0xb8/...`), while the VEX bytes change with register class, lane width, and element type. The `(%rdx)`, `64(%rdx)`, `64(%rdx,%rax)`, and `64(%rdx,%rax,4)` clusters are the clearest places to study ModRM/SIB effects.
