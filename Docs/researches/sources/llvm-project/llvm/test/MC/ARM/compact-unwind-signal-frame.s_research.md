# Research: sources/llvm-project/llvm/test/MC/ARM/compact-unwind-signal-frame.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/compact-unwind-signal-frame.s`
- Purpose: Mach-O unwind-format regression proving signal frames fall back to DWARF unwind encoding instead of compact ARM unwind.
- Important symbols/config: `armv7k-apple-ios`; `_f` with `.cfi_startproc`, `.cfi_signal_frame`, `bx lr`; `llvm-objdump --macho --unwind-info --dwarf=frames` checks compact encoding `0x04000000` and CIE augmentation `"zRS"`.
- Dependencies/integration: crosses MC CFI emission, Mach-O compact unwind generation, and DWARF CIE augmentation handling.
- Risks/study notes: compact-unwind/DWARF interaction is backend-specific; this file is narrowly scoped but high value for exception/unwind correctness.
