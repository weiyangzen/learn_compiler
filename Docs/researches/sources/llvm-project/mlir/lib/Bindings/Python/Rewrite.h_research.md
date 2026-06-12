# Research: sources/llvm-project/mlir/lib/Bindings/Python/Rewrite.h

## Purpose
This header declares and partially implements the shared Python rewrite binding wrappers used by `Rewrite.cpp`, including the CRTP base rewriter API and rewrite pattern set wrapper.

## Important APIs/data structures
`PyRewriterBase<DerivedTy>` stores an `MlirRewriterBase` and context reference, exposes `ip`, `replace_op` overloads for operation or values, and `erase_op`. `PyRewritePatternSet` wraps `MlirRewritePatternSet` with owned and non-owning constructors, destructor ownership behavior, `get`, `isOwned`, `add`, `addConversion`, and `bind`. The header also forward-declares `PyTypeConverter` and declares `populateRewriteSubmodule`.

## Control Flow
`PyRewriterBase::getInsertionPoint` reads the insertion block and operation-after-insertion from the C API. If there is no following operation, it returns an insertion point at the end of the parent block; otherwise it returns an insertion point before the operation after the insertion point. The static `bind` method emits common Python methods for any derived rewriter class. `PyRewritePatternSet` construction/destruction controls whether the underlying C pattern set is destroyed.

## Dependencies
The header depends on `mlir-c/Rewrite.h`, `IRCore.h`, and nanobind. It uses `PyMlirContext`, `PyInsertionPoint`, `PyBlock`, `PyOperation`, `PyOperationBase`, `PyValue`, and C rewrite APIs such as `mlirRewriterBaseReplaceOpWithOperation`, `mlirRewriterBaseReplaceOpWithValues`, and `mlirRewriterBaseEraseOp`.

## Integration Points
`Rewrite.cpp` defines the declared methods and uses `PyRewriterBase` for both normal and conversion rewriters. `MainModule.cpp` reaches this API through `populateRewriteSubmodule`. Python rewrite callbacks receive derived rewriter wrappers whose common behavior is supplied here.

## Risks
The base rewriter stores the raw C rewriter handle privately; derived classes must call into the base only while the underlying MLIR rewrite callback is active. The insertion-point reconstruction assumes the insertion block has a parent operation when appending to a block. Value replacement copies `PyValue` wrappers into a `std::vector<MlirValue>`, so wrapper conversion semantics must remain valid.

## Test/build signals
Build signals are successful inclusion by `Rewrite.cpp` and export visibility for `MLIR_PYTHON_API_EXPORTED` declarations. Runtime tests should inspect `rewriter.ip`, replace an op with another op, replace an op with values, erase an op, and confirm owned pattern sets free correctly while non-owning pattern sets are not frozen.
