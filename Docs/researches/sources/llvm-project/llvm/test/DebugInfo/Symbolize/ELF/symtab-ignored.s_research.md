# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-ignored.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/symtab-ignored.s`
- Purpose: ensure `.symtab` symbolization ignores `STT_SECTION` and `STT_TLS`.
- Important symbols/config: relocations reference section symbols `a` and `c`; TLS symbol `tls` lives in `.tbss`; symbolizer at address `0` should resolve to ordinary label `b` with filename `1.c`.
- Dependencies/integration: validates filtering logic over different ELF symbol classes.
- Risks/study notes: this guards against noisy section/TLS symbols shadowing real program labels.
