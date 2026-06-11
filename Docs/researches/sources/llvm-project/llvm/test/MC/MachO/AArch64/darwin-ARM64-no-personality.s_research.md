# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/darwin-ARM64-no-personality.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/darwin-ARM64-no-personality.s`
Compact unwind test for functions with no personality routine on macOS arm64, using `.cfi_*` directives and checking resulting `__compact_unwind` encodings. This integrates AArch64 CFI parsing, Mach-O unwind emission, and objdump unwind decoding.
