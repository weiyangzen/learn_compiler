# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/bitcode-strip-object.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/bitcode-strip-object.s`
- Purpose: Test for `llvm-bitcode-strip -r` on Mach-O objects, verifying removal of all `__LLVM` sections while preserving normal code. It creates several `__LLVM` subsection names (`__bundle`, `__bitcode`, `__cmdline`, `__swift_cmdline`, `__asm`) plus `_main`.
- Dependencies/integration/risk/study notes: The check is on section listing via `llvm-readobj --macho-segment --sections`. Risk is over- or under-matching section names under `__LLVM`, so the multiple subsection variants are important coverage.
