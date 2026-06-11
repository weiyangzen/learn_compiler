# Research: sources/llvm-project/llvm/test/MC/X86/x86_errors.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_errors.s`
This is the main X86/X64 negative parser/validator suite. It covers ambiguous suffixes, wrong-mode register/instruction use, invalid addressing forms, bad immediate ranges, parse-time symbol/register substitution mistakes, unsupported EVEX/VEX prefix decorators, and mode-specific instructions like `jrcxz`, `sysexitq`, `pbndkb`, and `%r16d`. It runs twice, once for x86_64 and once for i386, and checks mode-specific diagnostics. Integration role is critical: it defines the error surface and catches regressions where invalid forms are accidentally accepted. Study note: it mixes semantic validation with raw parser failures, so it is a good map of where errors are caught in the pipeline.
