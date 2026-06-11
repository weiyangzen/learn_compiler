# Research: sources/llvm-project/llvm/lib/Transforms/Utils/ProfileVerify.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/ProfileVerify.cpp`
Purpose: test-oriented injector/verifier for profile metadata, primarily to make MD_prof dropping/corruption observable in LLVM tests.

Important symbols/configuration: `DefaultFunctionEntryCount`, `AnnotateSelect`, `WeightsForTest`, `SelectTrueWeight`, and `SelectFalseWeight` control synthesized profile data. `ProfileInjector::inject()` adds function entry counts, `select` weights, and terminator weights, either from `BranchProbabilityAnalysis` or a rotating prime table for deterministic test-friendly small integers. `ProfileVerifierPass` checks presence of required metadata and entry counts.

Dependencies/integration: uses `BranchProbabilityAnalysis`, `ProfDataUtils::setBranchWeights()`, module-to-function adaptor wrapping, and an ignore list populated from `llvm.global_ctors`/`llvm.global_dtors`.

Risks: verifier is presence-based, not semantic consistency checking; injector intentionally skips zero-entry functions and “asm-only” naked-inline-asm functions; target instructions benefiting from `MD_prof` are limited to conditional/switch/indirect/callbr terminators plus optional `select`.

Study notes: this file is about regression-test scaffolding, not optimization. The injector tries hard not to perturb BPI behavior by persisting whatever BPI already derives.
