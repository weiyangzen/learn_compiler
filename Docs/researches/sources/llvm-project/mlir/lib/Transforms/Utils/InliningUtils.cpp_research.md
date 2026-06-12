# Research: sources/llvm-project/mlir/lib/Transforms/Utils/InliningUtils.cpp

## Purpose
Implements MLIR's reusable region and call inlining machinery. It provides the concrete algorithms behind `inlineRegion` and `inlineCall`, including legality dispatch through dialect inliner interfaces, operand/result remapping, optional cloning versus splicing, call-site location stacking, and signature conversion materialization.

## Important APIs/data structures
Key APIs are `InlinerInterface` dispatch methods, the overload set of `mlir::inlineRegion`, and `mlir::inlineCall`. Important helpers include `IRMapping` for SSA remaps, `CallOpInterface`/`CallableOpInterface` for call contracts, `DialectInlinerInterface::materializeCallConversion`, `CallSiteLoc` stacking through `stackLocations`, and `AttrTypeReplacer` for rewriting nested locations.

## Control Flow
The inliner first checks that source regions are non-empty, entry block arguments are mapped, destination and nested operations are legal to inline, and callable argument/result attributes can be handled. It splits the destination block, clones or moves source blocks, optionally remaps locations and operands, then either uses a single-block fast path that erases the inlined terminator or wires multi-block terminators to a post-insert block with replacement arguments. `inlineCall` wraps this with call/callee arity checks, conversion cast creation, call-level legality checks, and cleanup of temporary casts on failure.

## Dependencies
Depends on MLIR IR builders, builtin ops/locations, `IRMapping`, operation and block primitives, call interfaces, and LLVM debug/logging support. It also relies on dialect-provided inliner behavior for legality, terminator rewriting, argument/result attribute adaptation, conversion casts, and post-processing.

## Integration Points
This is a core utility used by inlining passes and dialect-specific call inliners. Dialects integrate by implementing inliner interfaces; call-like and callable ops integrate through MLIR's call interfaces. The location remapping path affects diagnostics and provenance for all users that request an inline location.

## Risks
Primary risks are SSA remapping mistakes when splicing instead of cloning, incorrect terminator handling in multi-block regions, mismatched argument/result attributes, conversion casts left behind after failed inlining, and dialect interfaces returning overly permissive legality. Location rewriting walks nested attributes and can be costly or semantically visible in diagnostics.

## Test/build signals
Build signals are the C++ transform utility target that owns `InliningUtils.h` implementations and any pass target linking it. Test signals should include inliner pass tests for single-block and multi-block callees, type conversion materialization, clone versus move behavior, call-site location propagation, and dialect-specific legality failures.
