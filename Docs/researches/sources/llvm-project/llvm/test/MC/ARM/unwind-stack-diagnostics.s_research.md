# Research: sources/llvm-project/llvm/test/MC/ARM/unwind-stack-diagnostics.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/unwind-stack-diagnostics.s`
Purpose: checks unwind directive consistency: `.cantunwind` cannot coexist with `.personality`. Important symbol is `multiple_personality_disorder`, with three `.personality` directives producing notes on the eventual `.cantunwind` error. Integration role is assembler-side EH metadata validation.
