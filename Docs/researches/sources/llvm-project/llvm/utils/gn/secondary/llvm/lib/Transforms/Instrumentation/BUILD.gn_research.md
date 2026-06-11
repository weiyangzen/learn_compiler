# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Transforms/Instrumentation/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Transforms/Instrumentation/BUILD.gn`
Purpose: defines `LLVMInstrumentation`. Key symbols: sanitizer passes, profiling, CFG/profile transforms, KCFI, metadata, MemProf, and related instrumentation utilities. Dependencies: Analysis, IR, MC, ProfileData, Support, TargetParser, TransformUtils. Integration: used by Passes, backends, `lli`, fuzzers, and security/profile tooling. Risks/study: multiple instrumentation families coexist; avoid conflating sanitizer, PGO, and metadata-only passes.
