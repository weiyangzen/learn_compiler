# Research: sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/suppress/s.opt.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/suppress/s.opt.yaml`
Purpose: remark dataset for suppression/filtering behavior in Swift-mode opt-viewer output. Important content: many `sil-generic-specializer` and `sil-inliner` remarks, but the generated golden keeps only the unsuppressed `main` inlining entry. Integration role: tests pass-name/function filtering rather than general rendering. Risk/study note: quotes and Swift mangled-like names are part of the display contract.
