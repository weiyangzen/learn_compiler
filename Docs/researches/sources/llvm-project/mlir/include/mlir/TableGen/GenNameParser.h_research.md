# Research: sources/llvm-project/mlir/include/mlir/TableGen/GenNameParser.h

## Purpose
This header declares the command-line parser that exposes registered mlir-tblgen generators.

## Important APIs/Data Structures
`GenNameParser` derives from `llvm::cl::parser<const GenInfo *>`. Its constructor populates parser choices for an option, and `printOptionInfo` customizes help output for registered generators.

## Control Flow
mlir-tblgen creates an LLVM command-line option using `GenNameParser`. The parser enumerates registered `GenInfo` objects, maps command-line names to generator pointers, and prints generator-specific descriptions in help output.

## Dependencies
It depends on LLVM command-line support and forward-declared `GenInfo`.

## Integration Points
It connects `GenRegistration`/`GenInfo` to mlir-tblgen's user-facing `-gen-*` options.

## Risks
The parser only sees generators linked into the tool binary. Help output depends on registration data being initialized before option parsing. Duplicate names or missing registrations can make generators inaccessible.

## Test/Build Signals
Tests should link a dummy generator, verify option parsing selects it, inspect help output, and check behavior for unknown generator names.
