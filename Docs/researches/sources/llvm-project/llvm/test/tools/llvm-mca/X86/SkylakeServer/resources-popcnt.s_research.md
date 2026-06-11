# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-popcnt.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-popcnt.s`
- Purpose: validates `popcnt` across widths and operand forms.
- Important symbols/config: same shape as `lzcnt`: 1 uOp / 3 cycles / 1.0 throughput for reg forms; memory forms are 2 uOps / 8 cycles.
- Dependencies/integration: depends on POPCNT instruction support and the SKX count-operation scheduler.
- Risks/study notes: this file is effectively a sibling sanity check to `lzcnt`; mismatches between them often indicate instruction-definition rather than scheduler issues.
