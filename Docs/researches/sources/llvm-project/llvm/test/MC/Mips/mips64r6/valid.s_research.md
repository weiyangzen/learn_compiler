# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/valid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/valid.s`
- Purpose/coverage: the main positive MIPS64r6 encoding/printer/MCInst suite, spanning aliases, branches, PC-relative ops, arithmetic, FP compare/classify/rounding ops, privileged ops, relocations, load/store `%hi/%lo` syntax, and warnings like deprecated `ssnop`.
- Notes: It uses `-show-encoding`, `-show-inst`, stderr warning checks, and symbol/fixup checks, so it is a dense integration test for parser, alias lowering, printer canonicalization, encoder, and warning machinery. Study it first when trying to understand what LLVM considers canonical MIPS64r6 assembly, especially for branch families and macro-like aliases (`move`, `neg`, `sll/srl/sra`, `rdhwr` re-emission via `.set push/pop`).
