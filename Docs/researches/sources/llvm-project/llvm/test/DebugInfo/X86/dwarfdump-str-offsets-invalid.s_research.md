# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-invalid.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-invalid.s`
Purpose: broad invalid-input matrix for `.debug_str_offsets` covering truncated 32-bit and 64-bit headers, invalid length, length past section end, overlapping contributions, wrong-width contribution referenced from a 64-bit unit, and offsets beyond section size. Nine CUs with different header widths and bases are used to drive specific diagnostics. Dependencies are per-unit contribution validation and section-wide overlap checking. Study note: this is the main negative suite for str-offsets invariants.
