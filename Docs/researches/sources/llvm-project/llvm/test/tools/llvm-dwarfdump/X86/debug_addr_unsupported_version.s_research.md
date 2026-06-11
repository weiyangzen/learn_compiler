# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_unsupported_version.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_unsupported_version.s`
- Purpose/role: mixed-case test showing unsupported `.debug_addr` versions emit errors while valid later contributions still dump.
- Key points: three consecutive tables use versions `6`, `5`, and `4`; only the middle one is accepted. Good study file for per-contribution recovery after prior failures.
