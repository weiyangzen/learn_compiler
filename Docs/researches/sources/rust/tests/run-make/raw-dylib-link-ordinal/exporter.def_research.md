# Research: sources/rust/tests/run-make/raw-dylib-link-ordinal/exporter.def

## Purpose

`sources/rust/tests/run-make/raw-dylib-link-ordinal/exporter.def` is a linker module-definition fixture for the `raw-dylib-link-ordinal` run-make case. It names DLL exports so the harness can validate raw or MSVC-style native linking behavior.

## Important APIs/Data Structures

- Module definition entries export `exported_function @13 NONAME`, `exported_variable @5 NONAME DATA`, `print_exported_variable @9 NONAME` and may include a `LIBRARY` declaration used by the platform linker.

## Control Flow

The linker consumes the file declaratively: the `LIBRARY` and `EXPORTS` sections decide which DLL symbols are made visible to later Rust or native links.

## Dependencies

- Depends on the MSVC/GNU-style linker understanding module-definition export syntax.
- Local same-test siblings include `driver.rs`, `exporter.c`, `lib.rs`, `output.txt`, `rmake.rs`.

## Integration Points

The local linker invocation in `raw-dylib-link-ordinal` consumes this definition file to establish exported names for the DLL/import-library side of the test.

## Risks

- Export names, ordinals, and decoration are linker-contract details; changing them can make the test fail before Rust behavior is reached.

## Test/Build Signals

- A successful DLL/import-library link with the declared exports confirms the definition file is accepted and the expected symbols are visible.
