# Research: sources/llvm-project/llvm/test/Object/Inputs/MachO/chained-fixups.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/MachO/chained-fixups.yaml`
Purpose: fixture for Mach-O `LC_DYLD_CHAINED_FIXUPS` in a small arm64 dylib. Important visible config is the `__DATA.__data` pointer content, the `LC_DYLD_CHAINED_FIXUPS` command, the compact `__LINKEDIT` blob, and the paired `DXIL`-style? no, the paired symbol table/export metadata for `_p` and `_ext`. Study note: this is ABI-heavy binary data; the comments document its provenance from `clang`/`ld`, which matters when comparing hand-authored YAML to linker-produced fixup encodings.
