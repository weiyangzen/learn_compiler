# Research: sources/llvm-project/mlir/unittests/Dialect/Transform/BuildOnlyExtensionTest.cpp

## Purpose
This file verifies transform dialect extension registration semantics, specifically the difference between registering a build-only extension and registering the full extension.

## Important APIs/Data Structures
The local `Extension` derives from `TransformDialectExtension<Extension>` and declares `func::FuncDialect` as a generated dialect in `init()`. Tests use `DialectRegistry`, `BuildOnly<Extension>`, `MLIRContext`, and `TransformDialect`.

## Control Flow
One test registers `BuildOnly<Extension>`, constructs a context, loads the transform dialect, and asserts that the func dialect was not loaded. The second registers `Extension` directly and asserts the func dialect was loaded with the transform dialect.

## Dependencies
Dependencies include transform dialect IR, func dialect ops, dialect registry support, MLIR context, and gtest.

## Integration Points
The tests integrate with extension loading behavior in `TransformDialect` and confirm that build-only extension registration can expose generated op building without applying generated dialect loading side effects.

## Risks
The tests rely on dialect load side effects as the observable behavior. If transform extension semantics change to decouple declaration and loading differently, the assertions may need adjustment.

## Test/Build Signals
Passing tests signal that build-only transform extensions avoid loading generated dialects, while full extensions still load generated dialect dependencies.
