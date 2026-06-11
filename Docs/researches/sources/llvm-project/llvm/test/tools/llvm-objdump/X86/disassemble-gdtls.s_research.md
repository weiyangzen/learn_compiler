# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-gdtls.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/disassemble-gdtls.s`
Purpose: checks display of a TLS General Dynamic sequence with ignored/undisplayed prefix nuances. Important symbols are `PR48901` and TLS variable `bar` in `.tdata`; comments note that `data16` prefixes should ideally be shown. Integration role is regression coverage for a previously problematic x86 TLS pattern; study note: the TODO marks a known output limitation.
