# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/redefine-symbol.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/redefine-symbol.s`
- Purpose: Symbol-renaming test for Mach-O `llvm-objcopy`, covering direct `--redefine-sym`, file-driven `--redefine-syms`, nonexistent-symbol no-op behavior, and interaction with `--strip-symbol`. It defines `_func` in `__text` and `_foo` in `__TEXT,__const`.
- Dependencies/integration/risk/study notes: Important behavioral detail is ordering: the test documents that redefine runs before strip, and also records a known limitation where stripping the renamed destination `_ba` does not yet work. This file is useful for studying pass ordering and current FIXME boundaries.
