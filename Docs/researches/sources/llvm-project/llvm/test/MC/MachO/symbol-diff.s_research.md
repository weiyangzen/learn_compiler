# Research: sources/llvm-project/llvm/test/MC/MachO/symbol-diff.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/symbol-diff.s`
Purpose: tests x86_64 subtraction relocation generation when a symbol in `__eh_frame` references a text label difference via `_g.eh: .quad LFB2-.`. It must emit `X86_64_RELOC_SUBTRACTOR` against `_g.eh` and `X86_64_RELOC_UNSIGNED` against `_g`. Study note: cross-section symbol differences inside coalesced EH-frame sections are a specialized Mach-O case.
