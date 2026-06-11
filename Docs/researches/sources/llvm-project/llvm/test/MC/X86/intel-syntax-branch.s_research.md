# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-branch.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-branch.s`
Purpose: distinguish direct vs indirect branch parsing in Intel syntax and validate `offset` restrictions. Important symbols/config: `call/jmp direct_branch`, bracketed memory-indirect forms, explicit `dword ptr`/`qword ptr`, and error cases for `offset` in unconditional branches on 32-bit. Integration role: tests parser lowering of ambiguous branch operands and mode-specific defaults; risk/study note: comments make the intended direct/indirect heuristics explicit.
