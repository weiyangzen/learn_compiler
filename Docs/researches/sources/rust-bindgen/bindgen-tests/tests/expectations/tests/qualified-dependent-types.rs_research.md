# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/qualified-dependent-types.rs

## Purpose

Qualified dependent C++ types: `Foo` and `Bar` lock down resolution of dependent type names in generated structs. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `Foo`, `Bar`; representation attributes: `repr(C)`.

## Control Flow

There is little runtime algorithmic flow: the file is primarily a generated ABI snapshot whose behavior is enforced by type definitions, constants, and compile-time layout checks.

## Dependencies

only Rust core/std language items required by the generated binding snapshot.

## Integration Points

Integrates with the bindgen expectation suite as the canonical Rust output for this header scenario.

## Risks

The main risk is drift between this expected Rust and bindgen output after parser, naming, layout, or codegen changes.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
