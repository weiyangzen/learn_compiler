# Research: sources/llvm-project/llvm/test/MC/ARM/basic-thumb-instructions.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/basic-thumb-instructions.s`
- Purpose: broad assembler regression for baseline Thumb1/Thumb2 syntax that should parse identically in `thumbv6` and `thumbv7`, plus big-endian encoding/fixup spot checks.
- Important symbols/config: `.syntax unified`, global `_func`, `RUN` lines for `llvm-mc -show-encoding` with `CHECK` and `CHECK-BE`; covers arithmetic, branches, loads/stores, `IT`-free aliases, PC/SP-relative forms, and fixup kinds like `fixup_thumb_adr_pcrel_10`, `fixup_arm_thumb_br`, `fixup_arm_thumb_bl`.
- Dependencies/integration: depends on LLVM MC ARM parser/encoder, alias lowering, endianness byte order, and `FileCheck`; acts as a dense acceptance suite for documented ARM ARM Thumb syntax.
- Risks/study notes: very alias-heavy (`neg` -> `rsbs`, negative `add sp` -> `sub sp`, literal `ldr` normalization); one `CHECK-ERRORS` tag on `orrs` looks unusual and is worth cross-checking against test prefix conventions.
