# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfmm.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfmm.s`
Purpose: MC/objdump coverage for SiFive matrix/micro-tile related RVV instructions, plus aliasing through `vsetvli` encodings that decode as `sf.vsettnt`. It validates both assembly-to-bytes and bytes-to-disassembly across `riscv32`/`riscv64`, and checks missing-feature diagnostics.
Important symbols/configuration: Requires `+xsfmmbase` for non-arithmetic ops and selectively `+xsfmm32a32f`, `+xsfmm32a8i`, `+xsfmm32a8f`, `+xsfmm64a64f` for arithmetic families. Covered mnemonics include `sf.vsettnt`, `sf.vsettn/m/k`, `sf.vlte*`, `sf.vste*`, `sf.vtmv.*`, `sf.mm.*`, `sf.vtzero.t`, plus baseline `vsetvl/vsetvli`.
Dependencies/integration: Depends on LLVM RISCV assembler feature gating, instruction aliases, encoding tables, and disassembler pretty-printing. It integrates several custom extension families in one file, so regressions in feature predicates or alias decode paths show up here.
Risks/study notes: The file mixes true custom mnemonics with raw `vsetvli` immediates that must redisassemble as custom aliases, so alias policy is a key study point. Error strings are extension-specific and descriptive; changing wording or predicate grouping will break tests.
