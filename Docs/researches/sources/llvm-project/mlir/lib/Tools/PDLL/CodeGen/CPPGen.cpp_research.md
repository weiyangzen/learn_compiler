# Research: sources/llvm-project/mlir/lib/Tools/PDLL/CodeGen/CPPGen.cpp

## Purpose
This file generates C++ code from a PDLL AST and a generated PDL module. The output defines `PDLPatternModule` subclasses and native function wrappers for inline PDLL constraints and rewrites.

## Important APIs/data structures
The public entry point is `mlir::pdll::codegenPDLLToCPP`. The private `CodeGen` class emits pattern classes, native constraint/rewrite functions, and the `populateGeneratedPDLLPatterns` helper. It uses `StringSet`/`SetVector` to track native functions and unique pattern names.

## Control Flow
Generation first scans the PDL module for referenced native functions and emits wrappers for referenced AST callables with code blocks. It then emits one anonymous-namespace struct per `pdl::PatternOp`, embedding the printed PDL pattern as an `R"mlir(...)"` string parsed at runtime. The generated constructor registers referenced native constraints and rewrites. Finally, it emits a templated population function that adds every generated pattern class to a `RewritePatternSet`.

## Dependencies
The file depends on PDLL AST nodes, PDL ops, MLIR module ops, ODS operation metadata, LLVM formatting/string utilities, and `TypeSwitch`.

## Integration Points
Generated C++ integrates with MLIR rewrite infrastructure through `PDLPatternModule`, `RewritePatternSet`, and native constraint/rewrite registration hooks.

## Risks
Inline code blocks are trimmed and inserted directly into generated C++, so semantic validation is deferred to C++ compilation. Optionality and constraint result modeling are marked TODOs. Native type selection depends on AST constraints and ODS operation native class names.

## Test/build signals
Signals include FileCheck-style generated C++ tests, compilation of generated code using native constraints/rewrites, and runtime pattern registration tests that ensure native callbacks are registered once.
