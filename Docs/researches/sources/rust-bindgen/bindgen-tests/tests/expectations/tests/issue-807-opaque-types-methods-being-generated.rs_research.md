# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-807-opaque-types-methods-being-generated.rs

## Purpose
checks method generation behavior around opaque and allowlisted types.

## Important APIs/Data Structures
structs `Pupper`, `Doggo`, `SuchWow`, opaque `Opaque`, and `Allowlisted`, plus generated `impl Opaque` methods.

## Control Flow
opaque methods, if emitted, call through generated extern wrappers; ordinary structs are layout placeholders.

## Dependencies
depends on C integer types, opaque byte storage, and extern method ABI where present.

## Integration Points
integrates opaque-type filtering with method allowlisting/blocklisting.

## Risks
risk is generating methods for types meant to be opaque or omitting methods for allowlisted APIs.

## Test/Build Signals
layout constants and method-wrapper compilation are the test signals.
