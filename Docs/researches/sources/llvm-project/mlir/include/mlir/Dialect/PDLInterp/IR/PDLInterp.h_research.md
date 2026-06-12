# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDLInterp/IR/PDLInterp.h

## Purpose
Public C++ header for the PDL interpreter dialect and its operation classes.

## Important APIs/Data Structures
Includes bytecode op interface support, PDL dialect and types, symbol table, function interfaces, infer-type interfaces, and side-effect interfaces. It includes generated dialect declarations, then defines `GET_OP_CLASSES` to include generated operation classes.

## Control Flow
No runtime control flow is implemented here. Compile-time macro expansion exposes generated dialect and operation declarations.

## Dependencies
Depends directly on PDL because the interpreter dialect operates on PDL handle types and declares `pdl::PDLDialect` as a dependent dialect in TableGen.

## Integration Points
Used by PDL-to-interpreter lowering, bytecode/interpreter execution support, and tools that inspect or transform `pdl_interp` IR.

## Risks
Generated op classes use function, symbol, infer-type, bytecode, and side-effect interfaces, so this wrapper must include the correct interface headers. Missing PDL type declarations would break most operation signatures.

## Test/Build Signals
Compilation of `PDLInterp.h` consumers is the primary signal. Dialect registration and parser/printer tests for `pdl_interp.func`, predicates, switches, and rewrites validate the exposed generated classes.
