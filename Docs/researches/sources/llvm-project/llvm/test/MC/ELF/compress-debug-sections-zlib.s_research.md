# Research: sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zlib.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zlib.s`
Comprehensive zlib compression test for `.debug_*` sections: only sufficiently large debug sections should be compressed, flags must reflect `SHF_COMPRESSED`, non-debug sections stay uncompressed, and `.debug_str` must round-trip through dwarfdump. It ties together assembler emission, ELF compressed section headers, and DWARF consumer compatibility.
