# Research: sources/llvm-project/llvm/test/TableGen/x86-fold-tables.td

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/TableGen/x86-fold-tables.td`
Purpose: lit/TableGen golden test for the X86 fold-table emitter. Config: two `RUN:` lines generate fold tables from `lib/Target/X86/X86.td` with `llvm-tblgen -gen-x86-fold-tables -asmwriternum=1`, then `diff` against `x86-fold-tables.inc`; comments document the manual repair path via `X86ManualFoldTables.def` or emitter logic. Dependencies/integration: depends on X86 target `.td` inputs and the tblgen backend; it guards ABI-relevant opcode-folding metadata generation. Risks/study notes: failures usually mean emitter heuristics or manual overrides drifted, not necessarily the test itself.
