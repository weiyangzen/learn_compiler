# Research: sources/rust/tests/run-make/msvc-wholearchive/dll.def

## Purpose

`sources/rust/tests/run-make/msvc-wholearchive/dll.def` is a linker module-definition fixture for the `msvc-wholearchive` run-make case. It names DLL exports so the harness can validate raw or MSVC-style native linking behavior.

## Important APIs/Data Structures

- Module definition entries export `hello`, `number` and may include a `LIBRARY` declaration used by the platform linker.

## Control Flow

The linker consumes the file declaratively: the `LIBRARY` and `EXPORTS` sections decide which DLL symbols are made visible to later Rust or native links.

## Dependencies

- Depends on the MSVC/GNU-style linker understanding module-definition export syntax.
- Local same-test siblings include `c.c`, `rmake.rs`, `static.rs`.

## Integration Points

The local linker invocation in `msvc-wholearchive` consumes this definition file to establish exported names for the DLL/import-library side of the test.

## Risks

- Export names, ordinals, and decoration are linker-contract details; changing them can make the test fail before Rust behavior is reached.

## Test/Build Signals

- A successful DLL/import-library link with the declared exports confirms the definition file is accepted and the expected symbols are visible.
