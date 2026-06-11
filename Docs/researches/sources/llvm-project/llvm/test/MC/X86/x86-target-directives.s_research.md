# Research: sources/llvm-project/llvm/test/MC/X86/x86-target-directives.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86-target-directives.s`
This is a minimal negative parser test proving `.code42` is rejected as an unknown directive. It exists to keep the accepted X86 target directives surface tight and to ensure the diagnostic is emitted only once. Integration role is purely directive parsing/diagnostics. Study note: useful as a template for adding future directive error cases.
