# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-invalid.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-invalid.s`
Purpose: negative test for pre-standard DWO/DWP `.debug_str_offsets.dwo` truncation. The section is a single byte, and in DWP mode the CU index explicitly points at that one-byte contribution; expected error is `length exceeds section size`. Dependencies are legacy str-offsets handling and, conditionally, package index consumption. Study note: this ensures old-format compatibility code still validates bounds.
