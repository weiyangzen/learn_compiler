# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file2.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-file2.yaml`
- Purpose: multi-document ELF fixture covering missing `STT_FILE`, invalid `st_name`, and `DATA` lookup with misleading debug-section symbols.
- Important symbols/config: doc 1 shows local/global/weak symbols with incomplete `STT_FILE` context; doc 2 has `StName: 0xffff` on an `STT_FILE` and expects an error; doc 3 places a weak `debug` symbol in `.debug` at `0x1001` and `code` in `.text` at `0x1000`, and `DATA 0x1001` should resolve to `code`.
- Dependencies/integration: stresses `yaml2obj`, symtab parsing, error reporting, and symbolizer data-command filtering.
- Risks/study notes: comments document known limitations: no filename for non-local symbols in mixed-file cases, and invalid `STT_FILE` currently loses the symbol name too.
