# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-ambiguous.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-ambiguous.s`
Purpose: negative test for ambiguous unsized Intel memory operands and misuse of `ptr`. Important symbols/config: unsized `inc/dec/mov/and/or/add/sub [eax]`, allowed pointer-sized defaults for `push/pop/call/jmp [eax]`, and diagnostics for `xmmword ptr xmm1`-style register misuse. Integration role: enforces parser rules on when memory size may be inferred and when it must be explicit; risk/study note: essential reference for Intel-syntax ambiguity policy.
