# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-dwp.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-dwp.s`
Purpose: validates DWP handling of `.debug_str_offsets.dwo` contributions shared across multiple CUs/TUs, including one pre-v5/GNU-style contribution. Important pieces are three string-offset contributions, mixed unit versions in `.debug_info.dwo`/`.debug_types.dwo`, and `.debug_cu_index`/`.debug_tu_index` section-column metadata pointing each unit at the right contribution. Dependencies are package index interpretation and per-unit string-offset base selection. Risk: wrong contribution routing will silently print strings from another object’s namespace.
