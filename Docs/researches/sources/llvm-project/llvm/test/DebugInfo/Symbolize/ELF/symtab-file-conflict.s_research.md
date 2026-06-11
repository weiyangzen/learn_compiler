# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file-conflict.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file-conflict.s`
- Purpose: regression for filename selection when symtab `STT_FILE` and `.debug_line` disagree.
- Important symbols/config: `.file "1.c"` then `.file 0 "/tmp" "0.c"`; symbolizer for `foo` should report `1.c:0:0`.
- Dependencies/integration: tests precedence rules in symtab-based filename recovery.
- Risks/study notes: comment explicitly calls the input bogus; test encodes LLVM’s chosen conflict-resolution policy: preceding `STT_FILE` wins.
