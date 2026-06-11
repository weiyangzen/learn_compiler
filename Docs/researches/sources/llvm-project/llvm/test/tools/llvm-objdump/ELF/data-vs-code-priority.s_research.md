# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/data-vs-code-priority.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/data-vs-code-priority.s`
Purpose: ensures code symbols win over object symbols when both share an address, and that both `STT_FUNC` and `STT_NOTYPE` count as code for disassembly headings. Key symbol pairs are `A1function/B1object`, `A2object/B2function`, `A3notype/B3object`, `A4object/B4notype`. Integration role is symbol-priority heuristics during disassembly; risk is sorting/type-precedence regressions.
