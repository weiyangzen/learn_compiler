# Research: sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/arm64-slice.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lipo/Inputs/arm64-slice.yaml`
Purpose: minimal arm64 Mach-O slice fixture. Important symbols/config are `cputype: 0x0100000C`, a `__compact_unwind` section with one relocation, three symbols (`_main`, `ltmp1`, `ltmp0`), and standard symtab/dysymtab commands. Integration role: canonical arm64 member for universal-binary tests and slice introspection. Risk/study note: presence of local temp symbols and unwind data makes it slightly richer than the i386/x86_64 minimal slices.
