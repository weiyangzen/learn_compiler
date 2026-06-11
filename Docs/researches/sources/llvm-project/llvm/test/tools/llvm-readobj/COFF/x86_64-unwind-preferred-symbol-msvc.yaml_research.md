# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/x86_64-unwind-preferred-symbol-msvc.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/x86_64-unwind-preferred-symbol-msvc.yaml`
MSVC-style preferred-symbol test where `.pdata` relocations point at `$LN4` labels and separate `$unwind$func*` symbols. The key behavior is that readobj should still print `func1`/`func2` for function ranges while using unwind-symbol names for unwind-info addresses. It complements the GCC-flavored case and is sensitive to COFF symbol-table tie-breaking.
