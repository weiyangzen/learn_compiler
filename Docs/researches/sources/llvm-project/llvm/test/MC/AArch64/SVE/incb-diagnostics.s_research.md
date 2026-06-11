# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/incb-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incb-diagnostics.s`
Purpose: negative parser coverage for scalar `incb`. Important checks reject wrong result register classes (`w0`, `sp`, vector form), invalid `mul` immediates `[1,16]`, and invalid predicate patterns/aliases. Integration role: validates the scalar “increment by vector-length bytes” pseudo/pattern syntax. Risks/study notes: this file shows how predicate-pattern operands can be numeric aliases as well as names like `pow2`/`vlN`.
