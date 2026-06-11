# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-cu-lists.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-cu-lists.s`
- Purpose/role: text diagnostic version of CU-list validation for `.debug_names`.
- Key points: expected failures are “indexes no CU,” “non-existing CU,” “duplicate indexed CU,” plus a warning for a real CU not covered by any name index. This file is the clearest reference for contribution-to-CU coverage rules.
