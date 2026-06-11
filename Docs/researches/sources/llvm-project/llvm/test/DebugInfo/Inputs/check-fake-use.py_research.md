# Research: sources/llvm-project/llvm/test/DebugInfo/Inputs/check-fake-use.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Inputs/check-fake-use.py`
Utility script that parses `llvm-dwarfdump` output to verify a formal parameter’s location list covers the full function body from `prologue_end` to `epilogue_begin`. Core logic uses regexes for `.debug_info`, `.debug_line`, and `.debug_loc`; risk is parser fragility against output-format changes, and the final error string contains a minor formatting typo in the message text.
