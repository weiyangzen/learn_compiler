# Research: sources/llvm-project/mlir/include/mlir/Transforms/CFGToSCF.h

## Purpose

`CFGToSCF.h` declares a generic transformation for lifting region CFG operations into structured control-flow operations supplied by a dialect-specific interface.

## Important APIs and Data Structures

- `CFGToSCFInterface` is the caller-implemented bridge.
- Interface hooks create structured branch-region ops, branch terminators, do-while loops, switch flag constants, temporary CFG switch ops, undef values, unreachable terminators, and optional conversion checks for multi-successor branches.
- Helpers `createSingleDestinationBranch` and `createConditionalBranch` wrap `createCFGSwitchOp`.
- `transformCFGToSCF(Region &, CFGToSCFInterface &, DominanceInfo &)` returns `FailureOr<bool>`.

## Control Flow

The transform analyzes a CFG-shaped region using dominance. It builds intermediate switch-style branches as needed, groups blocks into structured regions/loops, asks the interface to materialize target control-flow ops, and reports whether IR changed. Interface failures or violated preconditions fail the transform.

## Dependencies

The header depends on MLIR builders, dominance analysis, operations, regions, blocks, values, type ranges, and logical/failure result support.

## Integration Points

Dialect-specific transforms implement `CFGToSCFInterface` to target SCF-like operations. The transform requires branch operations implementing MLIR branch interfaces and integrates with dominance-aware pass pipelines.

## Risks

The IR is left in an unspecified state on failure. Preconditions require side-effect-free CFG ops, branch interfaces, and no produced successor operands. Interface implementations must preserve result types, region bodies, loop continuation semantics, and SSA dominance.

## Test and Build Signals

Signals include CFG-to-SCF conversion tests for branches, loops, multiple returns, infinite loops, dominance-sensitive values, and failure cases; verifier-clean output; and dialect-specific interface unit tests.
