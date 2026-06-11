# Research: sources/llvm-project/llvm/utils/UpdateTestChecks/asm.py

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/UpdateTestChecks/asm.py`
Architecture-specific assembly parsing and scrubbing support for the UpdateTestChecks tools. Most of the file is a catalog of target regexes (`ASM_FUNCTION_*_RE`) plus scrubbers that normalize whitespace and hide unstable details; x86 gets the most special handling for shuffles, stack offsets, RIP-relative references, and `retl`/`retq`.

`get_run_handler(triple)` does longest-prefix selection from triple to `(scrubber, function-regex)`, and `add_checks()` delegates to `common.add_checks()`. The biggest maintenance risk is regex drift: these patterns are tightly coupled to backend asm printer formats and triple naming.
