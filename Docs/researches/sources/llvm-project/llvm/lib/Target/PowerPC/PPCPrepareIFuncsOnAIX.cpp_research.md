# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCPrepareIFuncsOnAIX.cpp

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCPrepareIFuncsOnAIX.cpp`
- Purpose: Module pass that prepares AIX ifunc lowering by materializing metadata-carrying globals for each `GlobalIFunc`.
- Key symbols: `PPCPrepareIFuncsOnAIX`; per-ifunc global prefix `__update_`; section `__ifunc_sec`; constructor symbol `__init_ifuncs`; stat `NumIFuncs`.
- Implementation: For each ifunc, builds a private global `{ ptr @ifunc, ptr @resolver }`, aligns it to preferred pointer alignment, places it in `__ifunc_sec`, and attaches `MD_implicit_ref` metadata to keep the update record and constructor live.
- Dependencies: LLVM IR `Module`, `GlobalIFunc`, `FunctionType`, `GlobalVariable`, `ConstantStruct`, AIX descriptor semantics noted in comments, and `DataLayout`.
- Integration role: Bridges IR-level ifuncs to AIX’s descriptor-based runtime initialization scheme expected later in codegen/link.
- Risks/study notes: The pass assumes the constructor implementation exists elsewhere and that metadata-driven liveness is honored downstream. Comments state AIX function addresses are descriptor addresses; that ABI assumption is central to correctness.
