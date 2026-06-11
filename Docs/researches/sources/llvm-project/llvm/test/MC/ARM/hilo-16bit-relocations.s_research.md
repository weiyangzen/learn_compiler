# Research: sources/llvm-project/llvm/test/MC/ARM/hilo-16bit-relocations.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/hilo-16bit-relocations.s`
Purpose: checks Darwin textual preservation of `:lower16:` / `:upper16:` expressions involving a symbol difference from a label plus addend. Important symbols are `_t`, `L1`, and `L_foo$non_lazy_ptr`; configuration targets `armv7-apple-darwin`. Integration role is Mach-O relocatable expression formatting and movw/movt lowering; study note: the test is about printed assembly form, not object relocations.
