# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandaloneTypes.td

## Purpose
Defines the standalone dialect's example parameterized custom type.

## Important APIs/Data Structures
`Standalone_Type` template and `Standalone_CustomType` with mnemonic `custom`, one `StringRefParameter` named `value`, and assembly format `<value>`.

## Control Flow
Tablegen generates type declarations, definitions, parser/printer support, and type list fragments consumed by dialect registration.

## Dependencies
Depends on `mlir/IR/AttrTypeBase.td` and `StandaloneDialect.td`.

## Integration Points
Registered by `StandaloneDialect::registerTypes`, exposed through the C API and Python nanobind wrapper.

## Risks
Changing parameter or mnemonic format affects textual IR, C API construction, and Python tests.

## Test/Build Signals
Generated type files and successful printing of `!standalone.custom<"foo">`.
