# Research: sources/llvm-project/llvm/utils/UpdateTestChecks/mir.py

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/UpdateTestChecks/mir.py`
MIR-specific support for generating stable checks. `build_function_info_dictionary()` parses MIR documents, rewrites unstable virtual register numbers into deterministic FileCheck vars based on defining opcode via `mangle_vreg()`, and stores bodies as `common.function_body`; later helpers place checks either at function scope or inside the single basic block when appropriate.

Important integration points are the MIR/IR regexes, `find_mir_functions_with_one_bb()`, and `add_mir_checks*()` output placement logic. Risks include heavy dependence on MIR printer formatting and a suspicious suffix-removal line in `mangle_vreg()` (`base = base[: len("_PSEUDO")]`) that truncates rather than strips `_PSEUDO`.
