# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/orr-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orr-diagnostics.s`
Purpose: broad negative coverage for vector immediate/register `orr`, predicated vector `orr`, predicate `orr`, and movprfx hazards. It validates logical-immediate encodability, tied destructive operands, element-width matching, restricted predicates, `.b`-only predicate-logic typing, zeroing-only predicate mode, and alias-sensitive movprfx unpredictability cases. Risk: especially sensitive to alias selection between `orr` and `mov`.
