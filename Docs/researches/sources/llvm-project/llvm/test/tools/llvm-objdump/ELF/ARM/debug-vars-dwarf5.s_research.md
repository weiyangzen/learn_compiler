# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf5.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf5.s`
Purpose: DWARF5 version of the ARM `--debug-vars` test with both functions remaining in one `.text` section. Key pieces are DWARF5 `.debug_loclists`, `.debug_str_offsets`, `.debug_addr`, `foo`/`bar`, and FileCheck expectations for variable overlays without raw instruction bytes. Integration role is covering the single-section DWARF5 path distinct from the multi-section case; risk is that low/high PC and loclist interpretation changes can silently alter rendered ranges.
