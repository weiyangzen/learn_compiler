# Research: sources/llvm-project/llvm/test/MC/Mips/cpload-bad.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cpload-bad.s`
Purpose: negative coverage for `.cpload`. Important symbols/configuration: unsupported in MIPS16 mode, warns when used outside `.set noreorder`, and rejects invalid/non-register operands plus extra tokens. Integration role: enforces directive preconditions before any expansion happens; risk is silently generating incorrect GP setup sequences.
