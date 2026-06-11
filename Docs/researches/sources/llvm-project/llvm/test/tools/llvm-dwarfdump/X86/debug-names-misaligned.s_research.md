# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-misaligned.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-misaligned.s`
- Purpose/role: regression test that multiple `.debug_names` contributions are parsed even when the next one starts at a misaligned offset.
- Key points: the first contribution ends with an extra byte `42` before the second starts, and both indexes still need to dump valid entries. This targets offset-stepping robustness rather than semantic validation.
