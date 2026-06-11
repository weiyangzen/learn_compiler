# Research: sources/llvm-project/llvm/tools/llubi/lib/Interpreter.cpp

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/llubi/lib/Interpreter.cpp`
This is the core UB-aware instruction interpreter. `InstExecutor` combines `InstVisitor` with `ExecutorBase`, implements IR semantics for control flow, integer/FP ops, memory, calls, GEP, vector ops, intrinsics, attributes/metadata enforcement, NaN/denormal policy, and a non-recursive call-stack loop in `runMainLoop`; dependencies include `Library`, `PatternMatch`, vector utilities, and LLVM IR operator metadata. Integration role is the semantic engine behind `Context::runFunction`; major risks are partial coverage (unsupported instructions/inline asm/exceptions fall back to failure), many TODOs (pointer provenance/comparison, volatile tracking, byval/initializes), and high semantic complexity around poison, attributes, and floating-point corner cases.
