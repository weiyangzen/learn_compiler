# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-quote-reserved.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-quote-reserved.s`
Purpose: ensure Intel-syntax output quotes symbol names that would otherwise collide with registers, size keywords, or expression operators, while AT&T output stays unquoted. Important symbols/config: direct `call` to symbols named `rsi`, `byte`, `and`, etc., round-tripped through both Intel and AT&T syntax printers, plus disassembly checks that calls remain direct. Integration role: this is printer-focused but ABI-relevant because misquoting would change meaning on reassembly; risk/study note: especially important for round-trip stability.
