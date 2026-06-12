# Research: sources/llvm-project/mlir/include/mlir/Interfaces/RuntimeVerifiableOpInterface.td

## Purpose
This TableGen file defines `RuntimeVerifiableOpInterface`, an operation interface for generating IR that checks dynamic op invariants at runtime and aborts execution when verification fails.

## Important APIs/Data Structures
The single method is `generateRuntimeVerification(OpBuilder &builder, Location loc, function_ref<std::string(Operation *, StringRef)> generateErrorMessage) -> void`. It uses an `OpBuilder`, insertion location, and an error-message generator callback.

## Control Flow
A runtime verification pass calls the interface on operations that need dynamic checks. The implementation emits IR at the provided builder insertion point and uses the callback to construct operation-specific diagnostic strings.

## Dependencies
The file includes `mlir/IR/OpBase.td` and references `OpBuilder`, `Location`, `Operation`, `StringRef`, and LLVM `function_ref`.

## Integration Points
This interface complements static op verifiers for dynamic properties such as memref strides or sizes that are not statically known. Dialects implement it when they can lower invariant checks into executable IR.

## Risks
Generated checks must not disturb program semantics except on verification failure. Implementations need to avoid assuming static information that may not exist and must emit valid IR in the current insertion context.

## Test/Build Signals
Tests should check emitted runtime verification IR for dynamic valid and invalid cases, error-message content, and absence of checks for statically verified conditions when appropriate. Build success requires generated interface code.
