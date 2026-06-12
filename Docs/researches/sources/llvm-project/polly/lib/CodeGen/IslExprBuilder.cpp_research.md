# Research: sources/llvm-project/polly/lib/CodeGen/IslExprBuilder.cpp

## Purpose

`IslExprBuilder.cpp` lowers ISL AST expressions into LLVM IR values. It handles arithmetic, comparisons, boolean expressions, conditional short-circuit expressions, integer constants, identifiers, memory accesses, and address-of expressions for Polly-generated code.

The file is used whenever Polly needs to turn ISL-generated loop bounds, runtime checks, conditions, or access expressions into LLVM instructions.

## Important APIs and Data Structures

- `IslExprBuilder` owns references to the current `Scop`, `PollyIRBuilder`, ISL id-to-value map, global value map, `DataLayout`, original/generated `ScalarEvolution`, dominator tree, loop info, and start block.
- `create(isl_ast_expr *)` is the main dispatcher for ISL expressions.
- `createBool()` ensures an expression is materialized as `i1`.
- `createAccessAddress()` converts an ISL access expression into an LLVM pointer and element type.
- `createOpAccess()`, `createOpAddressOf()`, `createId()`, and `createInt()` handle leaf/access expression kinds.
- `createOpBin()`, `createOpUnary()`, `createOpNAry()`, `createOpSelect()`, `createOpICmp()`, `createOpBoolean()`, and `createOpBooleanConditional()` lower individual operation families.
- Overflow tracking is controlled by `OverflowTrackingChoice`, `polly-overflow-tracking`, `setTrackOverflow()`, `getOverflowState()`, and `createBinOp()`.

## Control Flow

The main lowering path enters `create()`, switches on ISL expression type, and delegates to operation, identifier, or integer handlers. Most operation handlers recursively call `create()` for operands, normalize integer widths, emit LLVM operations, free the consumed ISL expression, and return the new value.

Arithmetic operations use signed no-wrap operations when overflow tracking is disabled. When enabled, `createBinOp()` emits LLVM signed overflow intrinsics and updates an overflow state value that callers can inspect.

Memory access expressions flow through `createAccessAddress()`. It resolves the base `ScopArrayInfo` from the ISL id or an override map, remaps the base pointer through `GlobalMap`, linearizes multidimensional indices using dimension sizes expanded from SCEVs, and creates a GEP. `createOpAccess()` then loads from that address; `createOpAddressOf()` returns the address itself.

Comparison lowering detects pointer address comparisons and uses unsigned predicates when both operands are address-of expressions. Non-address pointer operands are converted to integers and compared with signed predicates after width normalization.

Boolean `and`/`or` normally lower to bitwise operations over `i1` values. Short-circuit forms split basic blocks, create a conditional control-flow diamond, and merge the result with a PHI.

## Dependencies

This file depends on `IslExprBuilder.h`, `RuntimeDebugBuilder`, Polly options, `ScopInfo`, and `GICHelper`.

LLVM dependencies include IRBuilder operations, overflow intrinsics, `SplitBlock`, dominator and loop info updates, `DataLayout`, scalar evolution expansion through `expandCodeFor`, and integer/pointer casting APIs.

It depends on ISL AST C APIs and wrappers for expression inspection, ids, values, and operation kinds.

## Integration Points

`BlockGenerators.cpp` uses `IslExprBuilder` to generate addresses for rewritten memory accesses and conditions for partial statement execution.

`IslNodeBuilder` uses it to lower loop bounds, guards, runtime checks, and AST node expressions created by `IslAst.cpp`.

`ScopInfo` provides `ScopArrayInfo` for array base pointers, dimensions, and element types. `GlobalMap` connects original SCoP values to generated values, including invariant loads and parallel subfunction arguments.

The overflow state can be incorporated into runtime checks by callers that request overflow tracking during expression generation.

## Risks

Integer type handling is conservative but imperfect. `getType()` defaults to i64 with a comment noting this is not generally correct, while constants wider than 64 bits get wider integer types. Type extension/truncation changes can affect correctness of bounds and address arithmetic.

Overflow tracking affects generated IR shape and dominance. The `OT_ALWAYS` mode intentionally keeps only the last overflow flag to avoid dominance problems; callers must understand the semantics they need.

Address linearization assumes dimension sizes are available and invariant enough to expand at the current insertion point. Missing or incorrect `ScopArrayInfo` dimensions can produce wrong GEPs.

Boolean short-circuit lowering mutates control flow and updates generated dominator/loop info. Incorrect insertion points or stale analysis pointers can create malformed IR.

Pointer comparison semantics are subtle. The code distinguishes address-of pointer comparisons from other pointer-derived comparisons to choose unsigned predicates; changes here can alter alias/runtime-check behavior.

## Test and Build Signals

This file is part of `ISL_CODEGEN_FILES` and compiled into `Polly`.

Relevant tests include codegen for affine access expressions, multidimensional arrays, large integer constants, floor/positive divisions, min/max/select expressions, runtime checks, pointer alias comparisons, short-circuit boolean conditions, and overflow tracking modes.

Failure signatures include verifier errors after block splitting, wrong runtime check values, incorrect GEP indexing, unexpected integer widths in generated IR, missing overflow checks, or changed output in Polly ISL codegen tests.
