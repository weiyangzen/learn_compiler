# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/disassemble-align.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/disassemble-align.s`
- Purpose: Alignment/formatting test for AArch64 disassembly output with `--no-print-imm-hex`. It checks tab alignment and `.word` fallback formatting by piping tabs to `|`.
- Dependencies/integration/risk/study notes: The instruction mix is `add`, `nop`, and raw `.word 0xffff`. This is a pure presentation regression test; the notable risk is spacing drift rather than decoding errors.
