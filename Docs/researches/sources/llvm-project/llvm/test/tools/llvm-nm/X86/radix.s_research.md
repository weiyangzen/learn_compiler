# Research: sources/llvm-project/llvm/test/tools/llvm-nm/X86/radix.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-nm/X86/radix.s`
Purpose: tests `llvm-nm` address formatting in decimal, octal, and hex. Important symbols/configuration: many global objects `i0`..`i24` laid out sequentially; RUN lines cover `--radix=d`, `--radix=o`, `-tx`, and `-t x`. Dependencies/integration: uses `llvm-mc` to build a real object and checks that symbol addresses are reformatted, not resorted incorrectly. Risks/study notes: chosen symbol names force lexicographic ordering (`i10` between `i1` and `i2`), so the test covers both output formatting and stable symbol ordering.
