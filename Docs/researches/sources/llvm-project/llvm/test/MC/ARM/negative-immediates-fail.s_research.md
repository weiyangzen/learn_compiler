# Research: sources/llvm-project/llvm/test/MC/ARM/negative-immediates-fail.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/negative-immediates-fail.s`
Purpose: negative tests for ARM-mode “negative immediate” canonicalization, showing cases where values like `0xFFFFFEEE` cannot be rewritten into a valid inverse/complement instruction form. Dependencies/integration: the file checks multi-note diagnostics from `llvm-mc` rather than encodings, and the main study note is that some failures expose both operand-shape issues and secondary architectural requirements like `thumb2` for `ORN`.
