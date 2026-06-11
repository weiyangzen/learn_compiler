# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/print-imm-hex-2.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/print-imm-hex-2.s`
Purpose: same immediate-formatting toggle in Intel syntax. It confirms `8`, `0x8`, `8h`, and `1000b` all normalize to the same printed immediate, either decimal or hex depending on the flag. Integration role: parity between AT&T and Intel asm printers.
