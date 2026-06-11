# Research: sources/llvm-project/llvm/lib/Transforms/IPO/Annotation2Metadata.cpp

Source group: `group-006643-4b513e4be458`
Grouped report: `Docs/researches/groups/group-006643-4b513e4be458_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/Annotation2Metadata.cpp`
- Purpose: converts Clang’s `@llvm.global.annotations` entries into per-instruction `!annotation` metadata, but only when annotation remarks are enabled.
- Important symbols: `convertAnnotation2Metadata()` validates the global shape loosely, extracts function and annotation string from 4-field structs, and calls `Instruction::addAnnotationMetadata()` on every instruction in the target function.
- Dependencies/integration: depends on LLVM IR constants/globals plus `OptimizationRemarkEmitter::allowExtraAnalysis`; this is a lightweight IPO pass that enriches IR for later remark/reporting consumers.
- Risks: very shape-dependent on the emitted `llvm.global.annotations` layout and silently skips malformed entries; it annotates every instruction in a function, which is broad and intentionally tied to whole-function annotate usage.
- Study notes: the pass is conservative about doing any work at all; if remark infrastructure is not requesting `"annotation-remarks"`, it returns preserved analyses unchanged.
