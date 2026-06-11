# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-error.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-error.s`
Purpose: collect parser diagnostics for unsupported syntax modes and malformed Intel operands. Important symbols/config: rejected `.intel_syntax prefix` and `.att_syntax noprefix`, symbol-vs-register confusion, bad `rip` usage, invalid scale/address expressions, malformed brackets, and invalid `ptr` uses. Integration role: front-end robustness test for error paths; risk/study note: especially useful for understanding intentional incompatibilities with gas.
