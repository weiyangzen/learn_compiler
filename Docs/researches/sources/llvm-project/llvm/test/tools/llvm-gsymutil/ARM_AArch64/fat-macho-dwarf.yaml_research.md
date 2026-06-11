# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/fat-macho-dwarf.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/fat-macho-dwarf.yaml`
Purpose: regression fixture for `llvm-gsymutil --convert` on a universal Mach-O containing both `armv7` and `arm64` slices, including the default “emit one GSYM per slice” behavior and the single-`--arch` path. Important data is the `!fat-mach-o` header plus two embedded `!mach-o` slices with independent `LC_SYMTAB`, `__TEXT`, `__LINKEDIT`, and `__DWARF` layouts; both slices expose one `_main`-style symbol and one DWARF subprogram. Dependencies are `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration-wise this exercises slice selection, architecture naming in output paths, symbol-table loading, DWARF loading, and pruning. Study notes: the two slices intentionally differ in Mach-O class and DWARF address size (`32-bit` ARM vs `64-bit` AArch64), which is the main risk area for cross-arch parsing and output naming.
