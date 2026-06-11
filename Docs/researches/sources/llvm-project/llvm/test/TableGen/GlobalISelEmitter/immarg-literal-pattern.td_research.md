# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg-literal-pattern.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg-literal-pattern.td`
Purpose: verifies literal matching for immarg intrinsics and for a custom generic instruction with an untyped immediate field, using `GIM_CheckLiteralInt` rather than regular type-based matching. Important symbols are `int_mytarget_sleep`, `G_TGT_CAT`, `TgtCat`, `SLEEP0/1`, and `CAT0/1`; risk is inserting unnecessary type checks on immarg positions or failing literal discrimination on custom opcodes.
