# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-full-names.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-full-names.s`
- Purpose: checks printed assembly spelling when `-ppc-asm-full-reg-names` is enabled, not just raw encoding.
- Important symbols/config: Linux GNU triples, `-ppc-asm-full-reg-names`, and `CHECK-BE-SAME` / `CHECK-LE-SAME` for the 8-byte prefixed `paddi` encoding.
- It verifies that numeric-register input like `addi 1, 2, 700` is rendered back as `addi r1, r2, 700`, and that aliasing still prints canonically (`addi 1, 0, 700` becomes `li r1, 700`).
- Dependencies/integration: exercises the MC printer plus instruction alias selection, especially for prefixed instructions whose encoding spans two words.
- Risks: small file, so it is targeted rather than comprehensive; it mainly guards formatting regressions around register naming and a few alias/printer paths.
- Study notes: useful for distinguishing parser acceptance from printer policy; input may be shorthand, but expected output is the canonical full-register-name form.
