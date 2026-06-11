# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug_frame-invalid-cie-offset.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug_frame-invalid-cie-offset.s`
Purpose: negative `.debug_frame` test where an FDE contains an invalid 32-bit CIE pointer `0x12345678`. Expected dump prints `cie=<invalid offset>` and emits follow-on row-decoding/CIE-resolution errors. Dependency is frame record lookup and bounds checking in dwarfdump. Study note: this protects against crashes and misleading successful decodes on corrupt frame data.
