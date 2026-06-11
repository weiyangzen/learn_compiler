# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/psel.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/psel.s`
- Purpose: positive encoding/disassembly coverage for `psel`.
- Important symbols/config: tests `.b/.h/.s/.d` indexed predicate sources and also accepts `pn*` predicate-as-counter syntax while disassembling back to ordinary `p*`.
- Dependencies/integration: standard MC/object/disassembly checks under `+sme`.
- Risks/study notes: useful for studying width-dependent immediate packing in predicate operations; aliasing from `pn15` to `p15` is explicit.
