# Research: sources/llvm-project/mlir/include/mlir/Transforms/Passes.h

## Purpose
Exposes public constructor declarations and registration support for MLIR transform passes.

## Important APIs/Data Structures
Generated `GEN_PASS_DECL_*` macros declare pass classes/options for transform passes. Manual constructors include configured canonicalizer creation, two inliner overloads with operation-specific pipelines, print-op-stats stream overloads, and `createCompositeFixedPointPass`.

## Control Flow
Clients include this header to instantiate passes or register all transform passes through generated `GEN_PASS_REGISTRATION`. Most pass details are generated from `Passes.td`; this header adds constructors requiring non-default runtime arguments.

## Dependencies
Depends on MLIR pass APIs, pass manager, greedy rewrite configuration, location snapshot and graph view headers, LLVM debug support, and generated `Passes.h.inc`.

## Integration Points
This is the main include for tools and pipelines that need core transform passes such as canonicalize, CSE, inliner, mem2reg, SROA, symbol DCE, and visualization passes.

## Risks
Generated declarations must match `Passes.td`; stale generated headers cause compile failures. Constructor overloads that accept streams or pass managers require callers to manage lifetimes and pipeline validity.

## Test/Build Signals
Build depends on TableGen output from `Passes.td`. Registration tests should confirm all generated pass names are available and manual constructors preserve configured options.
