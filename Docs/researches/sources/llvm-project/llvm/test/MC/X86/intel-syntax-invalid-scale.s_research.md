# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-invalid-scale.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-invalid-scale.s`
Purpose: diagnostics for illegal Intel address scales, especially negative scales. Important symbols/config: scales `64/32/16`, explicit `*-8`, `-1*rdx`, and several forms checked for caret placement in the emitted error. Integration role: parser validation plus source-location quality for Intel expressions; risk/study note: strong emphasis on diagnostics, not codegen.
