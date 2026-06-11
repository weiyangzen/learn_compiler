# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCPredicates.cpp

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCPredicates.cpp`
- Purpose: implements semantic transforms on PPC branch predicates.
- Important symbols: `InvertPredicate` maps each condition to its logical inverse, including hint-preserving plus/minus variants; `getSwappedPredicate` adjusts predicates for operand-swapped comparisons.
- Dependencies: `PPCPredicates.h` enum values and `llvm_unreachable`.
- Integration role: supports branch/cmp canonicalization without needing ad hoc BO/BI bit manipulation at call sites.
- Risks: exhaustive `switch`es mean new predicate enum members must be updated here or debug builds will hit `llvm_unreachable`.
- Study notes: bit-predicate forms (`PRED_BIT_SET`, `PRED_BIT_UNSET`) are invertible but explicitly invalid for swap transformation.
