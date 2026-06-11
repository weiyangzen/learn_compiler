# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/scvtf-diagnostics.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/scvtf-diagnostics.s`
- Purpose: negative test for SME2 multi-vector integer-to-float conversion `scvtf`, concentrating on mismatched vector-list shape and suffix compatibility.
- Important symbols/configuration: one `RUN` line with `not llvm-mc`; checks cover “invalid number of vectors”, the stricter aligned 2-vector-list rule, and generic operand rejection for `.h` source lists against `.s` destinations.
- Dependencies: operand matching for paired vector-list source/destination operands, including list cardinality and matching element types.
- Integration role: protects parser semantics for list-to-list conversions, especially that both sides must have the same valid vector grouping.
- Risks/study notes: the mixture of “invalid number of vectors” and “invalid operand” shows validation likely happens in stages; backend refactors that reorder these stages can break diagnostics even if semantics remain correct.
