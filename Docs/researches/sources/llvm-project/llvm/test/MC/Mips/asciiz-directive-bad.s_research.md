# Research: sources/llvm-project/llvm/test/MC/Mips/asciiz-directive-bad.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/asciiz-directive-bad.s`
Purpose: negative coverage for MIPS-only `.asciiz` parsing. Important symbols/configuration: rejects numeric operands, trailing garbage after a string, and dangling commas with precise diagnostics. Integration role: parser correctness test for a target-specific alias; risk is accepting malformed input or reporting generic errors.
