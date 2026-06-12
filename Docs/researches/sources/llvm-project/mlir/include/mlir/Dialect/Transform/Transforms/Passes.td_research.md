# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Transforms/Passes.td

## Purpose
Declares Transform dialect passes for static checking, effect inference, library preloading, and transform interpretation.

## Important APIs/data structures
Defines `CheckUsesPass`, `InferEffectsPass`, `PreloadLibraryPass`, and `InterpreterPass`. Options include transform library paths, debug payload root tag, debug trailing arg bindings, disabling expensive checks, and the interpreter entry point.

## Control flow
`CheckUsesPass` statically analyzes transform side effects for potential use-after-free. `InferEffectsPass` annotates callable symbol arguments with inferred effects. `PreloadLibraryPass` loads transform libraries into the Transform dialect. `InterpreterPass` locates the entry point and applies it to payload IR with optional debug bindings.

## Dependencies
Includes `PassBase.td`. The preload and interpreter passes declare dependency on `TransformDialect`.

## Integration points
These passes are exposed through generated C++ declarations and pass registration, and are used in MLIR pass pipelines that execute or prepare Transform IR.

## Risks
`CheckUsesPass` is conservative and may report potential use-after-free on feasible or infeasible paths. Preloading is explicitly limited to one pass per context. Debug binding syntax must stay aligned with interpreter utilities.

## Test/build signals
Pass pipeline tests should cover registration names, options parsing, static warnings, inferred effects, library preloading, entry point selection, debug root tags, and expensive-check toggling.
