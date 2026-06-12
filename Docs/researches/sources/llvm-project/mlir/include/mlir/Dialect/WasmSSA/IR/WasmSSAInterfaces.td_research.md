# Research: sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/IR/WasmSSAInterfaces.td

## Purpose
This TableGen file defines WasmSSA operation interfaces and native traits for WebAssembly-style labels, branching, imports, and constant-expression behavior.

## Important APIs/Data Structures
`LabelLevelOpInterface` exposes `getLabelTarget()` and verifies that implementers are terminators and satisfy label-level scope rules. `LabelBranchingOpInterface` exposes `getExitLevel()`, `getTargetOp()`, `getTarget()`, and a static `getTargetOpFromBlock` helper. `ImportOpInterface` exposes module/import names, a symbol name, and a qualified import name. Native traits `ConstantExpressionInitializerOpTrait` and `ConstantExprOpTrait` bridge to C++ traits in `WasmSSAInterfaces.h`.

## Control Flow
Generated interface methods route label branches from an operation's block and exit level to the corresponding enclosing label-level operation, then to its target block. Verification delegates to C++ detail functions for branch target scope and label-level correctness.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/IR/BuiltinAttributes.td`. It depends on C++ verifier and trait declarations from `WasmSSAInterfaces.h`.

## Integration Points
`WasmSSAOps.td` attaches these interfaces to block-like, branch, function/import, and constant-expression-related operations. Generated headers are included by `WasmSSAInterfaces.h` and `WasmSSA.h`.

## Risks
Branching semantics depend on correct interpretation of Wasm nesting levels. The default `getTarget` implementation assumes `getTargetOp()` succeeds. Import interface default symbol behavior assumes concrete ops expose `getSymNameAttr()`.

## Test/Build Signals
TableGen should emit op interface declarations/definitions. Tests should verify branch target resolution across nested block/loop/if scopes, import qualified name behavior, and interface verification diagnostics.
