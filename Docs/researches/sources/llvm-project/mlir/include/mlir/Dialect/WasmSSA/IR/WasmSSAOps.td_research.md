# Research: sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/IR/WasmSSAOps.td

## Purpose
This TableGen file defines the WasmSSA operation set. It models WebAssembly constructs in SSA form, including block/loop/if control flow, branches, functions and calls, imports, globals, locals, memory/table definitions, returns, numeric arithmetic, comparisons, shifts/rotates, conversions, and unary numeric operations.

## Important APIs/Data Structures
`WasmSSA_Op` is the base op class. `WasmSSA_BlockLikeOp` factors common block/loop behavior with inputs, body region, successor target, `LabelLevelOpInterface`, and a `createBlock()` helper. Key ops include `WasmSSA_BlockOp`, `LoopOp`, `BlockReturnOp`, `BranchIfOp`, `ConstOp`, `FuncOp`, `FuncCallOp`, `FuncImportOp`, `GlobalOp`, `GlobalImportOp`, `GlobalGetOp`, `IfOp`, local get/set/tee ops, memory/table ops and imports, and `ReturnOp`. Operation class templates define binary numeric ops, comparisons, shifts/rotates, conversions, and unary numeric ops.

## Control Flow
Control-flow operations model Wasm nesting through label interfaces and successor blocks. Blocks and loops create regions with arguments corresponding to operation inputs. `IfOp` owns if/else regions and a successor target. Branch operations encode an exit level and optional values. Function-like ops expose callable regions, argument/result types, and symbol visibility derived from export flags.

## Dependencies
The file includes WasmSSA base, types, and interfaces plus Function, InferType, BuiltinAttribute, and Symbol TableGen interfaces. It depends on type constraints from `WasmSSATypes.td` and on native traits/interfaces from `WasmSSAInterfaces.td`.

## Integration Points
Generated op classes are included by `WasmSSA.h`. The operations integrate with MLIR function and symbol infrastructure, constant-expression validation, import handling, and label-based branch verification.

## Risks
Several ops have custom assembly formats or verifiers; generated declarations require matching C++ implementations. The Wasm control-flow model is nontrivial because branch levels target enclosing label scopes rather than direct SSA successors. Numeric op type constraints must match WebAssembly semantics; broad constraints on bitwise ops over numeric types may need careful verifier or lowering coverage.

## Test/Build Signals
Build should generate `WasmSSAOps.h.inc`, `.cpp.inc`, dialect, and type includes. Tests should cover parsing/printing of custom formats, function visibility/export behavior, branch level verification, local type consistency, global constant-expression initializers, import symbol behavior, and numeric/conversion verifier cases.
