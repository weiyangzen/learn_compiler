# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf5-sections.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/debug-vars-dwarf5-sections.s`
Purpose: same feature family as above, but DWARF5 and `-ffunction-sections`, so `foo` and `bar` live in `.text.foo` and `.text.bar`. Important config is `--dwarf-version=5`; important sections are `.debug_str_offsets`, `.debug_loclists`, `.debug_rnglists`, `.debug_addr`, and section-local address/range tables. Integration role is verifying that per-function/per-section DWARF5 ranges still map correctly into `--debug-vars`; risk is sensitivity to DWARF5 encodings and section header naming.
