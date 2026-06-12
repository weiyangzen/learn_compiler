# Research: sources/llvm-project/mlir/lib/Rewrite/FrozenRewritePatternSet.cpp

## Purpose
Builds immutable rewrite pattern sets from mutable `RewritePatternSet`s, organizing native patterns and compiling optional PDL patterns to bytecode.

## Important APIs/data structures
`FrozenRewritePatternSet::Impl` receives native op-specific, interface/trait-expanded, any-op, and PDL bytecode patterns. `convertPDLToPDLInterp` lowers PDL modules into PDL interpreter dialect when enabled.

## Control Flow
The constructor filters native patterns by enabled/disabled labels, indexes root-kind patterns directly, expands interface/trait root patterns over registered operations, and stores any-op patterns separately. If PDL patterns exist, it lowers them through a local pass manager, verifies a matcher function exists, then constructs `detail::PDLByteCode`.

## Dependencies
Depends on `FrozenRewritePatternSet.h`, local `ByteCode.h`, side-effect analysis, pass manager, and conditional PDL conversion/dialect headers.

## Integration Points
Consumed by `PatternApplicator` and other rewrite drivers as the stable pattern container.

## Risks
Interface/trait pattern expansion depends on operations registered in the pattern context. PDL lowering failure is fatal. Debug counters may skip lowering, causing PDL patterns to be silently unavailable after matcher-function check.

## Test/build signals
Tests should cover label filtering, root/interface/trait/any-op indexing, PDL lowering, and disabled PDL behavior.
