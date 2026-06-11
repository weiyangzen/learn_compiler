# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCPredicates.h

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCPredicates.h`
- Purpose: defines the PPC branch predicate encoding model and helper accessors.
- Important symbols: `enum Predicate` stores `(BI << 5) | BO` encodings plus special bit predicates; `BranchHintBit` isolates taken/non-taken hint bits; inline helpers split and recombine condition and hint portions.
- Dependencies: standalone header, intentionally `#undef PPC` twice to avoid namespace macro collisions from host toolchains/generated code.
- Integration role: shared predicate vocabulary for branch lowering, analysis, and transformation code.
- Risks: representation packs hint bits into the same integer as the condition, so direct equality tests must account for hint-preserving variants.
- Study notes: `PRED_SPE` aliases `PRED_GT`, documenting SPE compare semantics without inventing a distinct encoding.
