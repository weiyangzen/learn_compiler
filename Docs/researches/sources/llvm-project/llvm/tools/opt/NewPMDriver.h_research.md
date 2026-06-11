# Research: sources/llvm-project/llvm/tools/opt/NewPMDriver.h

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt/NewPMDriver.h`
Purpose: declares the public driver API and enums used by `opt`’s new pass manager path.  
Important symbols/deps: exported CLI option declarations, `opt_tool::OutputKind`, `VerifierKind`, `PGOKind`, `CSPGOKind`, `printPasses`, and `runPassPipeline`.  
Integration/risk/study notes: this header is deliberately narrow to keep old/new PM headers separated across translation units; downstream `opt` variants can call `optMain` plus this API surface.
