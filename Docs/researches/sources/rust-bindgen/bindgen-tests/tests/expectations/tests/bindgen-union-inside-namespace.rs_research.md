# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bindgen-union-inside-namespace.rs

## Purpose
This snapshot verifies that unions inside C++ namespaces are emitted in the correct Rust module hierarchy.

## Important APIs/data structures
The output is rooted under `root` modules mirroring source namespaces. Inside the namespace, bindgen emits a `#[repr(C)]` union and any related structs or layout assertions. Union fields use generated names and raw C-compatible types.

## Control flow
There is no runtime control flow. Any `Default` implementation for the union zero-initializes storage.

## Dependencies
The file depends on Rust modules, `ManuallyDrop` if non-`Copy` union payloads are present, raw C types, and standard layout checks.

## Integration points
It is a golden output for namespace-qualified union generation and path resolution.

## Risks
Union placement is path-sensitive. If bindgen emits the union at the wrong module level, downstream references and namespace parity break. Union field access remains unsafe.

## Test/build signals
Compilation validates module paths and union syntax. Layout assertions validate union size, alignment, and field offsets at zero.
