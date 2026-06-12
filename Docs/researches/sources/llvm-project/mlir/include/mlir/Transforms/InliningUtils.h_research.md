# Research: sources/llvm-project/mlir/include/mlir/Transforms/InliningUtils.h

## Purpose
Defines the inlining utility interface and overloads for inlining regions or callable operations into call sites. It centralizes dialect hook dispatch and the public transformation functions used by MLIR inliner code.

## Important APIs/Data Structures
`InlinerInterface` is a `DialectInterfaceCollection<DialectInlinerInterface>`. It exposes legality hooks for calls, regions, and operations; recursive-analysis control; terminator handling; argument/result conversion hooks; inlined-call block processing; and single-block optimization permission. `CloneCallbackSigTy`/`CloneCallbackTy` describe how source regions are cloned or moved.

## Control Flow
Callers invoke `inlineRegion` with an interface, clone callback, source region, inline point, value mapping or inlined operands, result replacements, expected result types, optional inline location, and clone/splice mode. `inlineCall` wraps region inlining for a `CallOpInterface` and `CallableOpInterface`.

## Dependencies
Uses MLIR IR attributes, dialect interface collection, locations, regions, value ranges, and generated `DialectInlinerInterface` declarations. It depends on dialects registering `DialectInlinerInterface` implementations to customize behavior.

## Integration Points
This is the primary bridge between generic inlining and dialect-specific semantics. Dialects plug in legality, argument/result materialization, terminator rewriting, and post-processing through the interface. Transform passes and custom inliners call these helpers rather than rewriting regions ad hoc.

## Risks
Inlining must be all-or-nothing on failure, so implementation code must preserve rollback behavior. Incorrect terminator handling can leave dangling results or malformed control flow. In-place region splicing changes ownership and must only be used when the source callable can be consumed.

## Test/Build Signals
Build requires generated `mlir/Transforms/DialectInlinerInterface.h.inc`. Tests should include legality rejection, argument/result attribute handling, region result type mismatches, location rewriting, clone versus splice behavior, and dialect `processInlinedCallBlocks` callbacks.
