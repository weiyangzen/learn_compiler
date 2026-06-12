# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/opencl_vector.rs

## Purpose

OpenCL vector typedefs: `float4`, `float2`, and `foo` preserve vector-like ABI typedef names in generated Rust. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes type aliases: `float4`, `float2`; public functions/methods: `foo`.

## Control Flow

Extern declarations have no Rust body; runtime control transfers directly across the C ABI boundary when callers invoke the generated functions or access statics.

## Dependencies

C ABI extern blocks and exported symbol/link-name attributes.

## Integration Points

Integrates with the native linker through generated C ABI symbols, including any `link_name` spelling in the snapshot.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime.

## Test/Build Signals

Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings. Successful checking requires the generated extern signatures to type-check even though the symbols are not necessarily linked in expectation tests.
