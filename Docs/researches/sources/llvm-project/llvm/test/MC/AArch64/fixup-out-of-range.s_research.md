# Research: sources/llvm-project/llvm/test/MC/AArch64/fixup-out-of-range.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/fixup-out-of-range.s`
Purpose: broad out-of-range/alignment diagnostics for many fixups. Key cases cover `adr`, literal `ldr`, conditional/unconditional branches, load/store scaled offsets, `tbz`, absolute MOV chunks, TLS misuse, and a Windows-only `adrp external+0x1000000`; integration is fixup validator coverage across ELF/COFF, with risk in target-specific addend rules.
