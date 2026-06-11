# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/data-command-symtab.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/data-command-symtab.yaml`
- Purpose: ELF/yaml2obj fixture verifying `llvm-symbolizer` `DATA` queries use generic symtab address lookup across symbol types.
- Important symbols/config: `.text` at `0x1000`, `.data` at `0x2000`; symbols `func` (`STT_FUNC`), `data` (`STT_OBJECT`), and `notype` (implicit `STT_NOTYPE`) with distinct ranges.
- Dependencies/integration: feeds `yaml2obj` then `llvm-symbolizer --obj=%t 'DATA ...'`.
- Risks/study notes: comment explicitly states function and data symbols are treated uniformly internally; the test guards that design.
