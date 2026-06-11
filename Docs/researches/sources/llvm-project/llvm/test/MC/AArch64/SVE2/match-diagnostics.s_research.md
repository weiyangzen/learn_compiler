# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/match-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/match-diagnostics.s`
Purpose: negative validation for predicate-producing `match`, covering restricted predicate source range, `/z` vs `/m` mode, valid destination predicate class, invalid element widths, and MOVPRFX incompatibility. Integration role is matcher coverage for instructions that write predicate registers rather than Z registers. Study note: destination predicates must be `.b` or `.h`; `.s/.d` predicate destinations are explicitly rejected.
