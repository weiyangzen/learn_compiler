# Research: sources/llvm-project/mlir/include/mlir/ABI/ABIRewriteContext.h

## Purpose
This header defines the dialect-independent ABI classification data model and the abstract `ABIRewriteContext` interface used by dialect-specific ABI lowering rewrites. It separates target/classification decisions from the dialect-specific mechanics of rewriting functions and call sites.

## Important APIs/Data Structures
`ArgKind` enumerates ABI passing strategies: `Direct`, `Extend`, `Indirect`, `Ignore`, and `Expand`. `ArgClassification` stores the kind, optional coerced type, indirect alignment, sign-extension flag, flattening flag, and byval ownership flag, with factory helpers for common cases. `FunctionClassification` groups return classification and per-argument classifications. `ABIRewriteContext` declares virtual methods `rewriteFunctionDefinition`, `rewriteCallSite`, and `getDialectNamespace`.

## Control Flow
An ABI lowering pass classifies a function signature, creates a `FunctionClassification`, and then dispatches through a concrete `ABIRewriteContext`. The context rewrites function definitions by lowering signatures and adapting bodies, and rewrites call sites by coercing arguments/results and handling indirect returns.

## Dependencies
It depends on MLIR builders, operations, types, values, and `FunctionOpInterface`, plus `llvm::Align`. It uses MLIR `LogicalResult`, `OpBuilder`, `Type`, and `SmallVector` conventions.

## Integration Points
Concrete contexts are expected for dialects such as CIR or FIR. The interface integrates with an ABI classification layer, MLIR function-like operation interfaces, and dialect-specific operation builders for coercions, loads/stores, and call rewrites.

## Risks
The abstraction assumes the classification fully describes all rewrite needs; missing ABI details could require extending `ArgClassification`. Implementations must preserve semantics across function body adaptation, call-site adaptation, indirect arguments, ignored values, and expanded aggregates. Alignment and ownership flags must be interpreted consistently by dialect-specific lowering.

## Test/Build Signals
Tests should supply synthetic classifications and verify rewritten function signatures and call sites for direct, extend, indirect, ignore, and expand cases. Build signals include successful compilation of dialect-specific subclasses against the abstract interface.
