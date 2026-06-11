# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips3-wrong-error.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips3-wrong-error.s`
Purpose: regression test for r6 handling of removed MIPS III unaligned doubleword/word load-store families and their pseudo names.
Important symbols/configuration: `ldl/ldr/sdl/sdr/lwl/lwr/swl/swr` expect feature-gating errors; `ldle/ldre/sdle/sdre` expect `unknown instruction`; `lwle/lwre/swle/swre` expect invalid-operand errors.
Dependencies/integration: exercises exact diagnostic routing for removed memory instructions in r6.
Risks: as in the other `wrong-error` file, this codifies current imperfect diagnostics.
Study notes: separates “recognized but unavailable” from “not recognized at all” cases within closely related mnemonic families.
