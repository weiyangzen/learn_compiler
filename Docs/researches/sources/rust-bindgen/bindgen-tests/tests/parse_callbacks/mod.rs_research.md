# Research: sources/rust-bindgen/bindgen-tests/tests/parse_callbacks/mod.rs

## Purpose
This Rust source supports bindgen parse callback behavior in the bindgen test suite. It contains 218 lines and operates on the Rust side of the fixture harness rather than defining a C/C++ input header.

## Important APIs/Data Structures
Imports include `bindgen::callbacks::*`, `bindgen::FieldVisibilityKind`. Primary structs are `RemovePrefixParseCallback`, `PrefixLinkNameParseCallback`, `EnumVariantRename`, `StructFieldRename`, `BlocklistedTypeImplementsTrait`, `FieldVisibility`, `TypeVisibility`. Functions include `new`, `generated_name_override`, `generated_link_name_override`, `enum_variant_name`, `field_name`, `blocklisted_type_implements_trait`, `field_visibility`, `wrap_as_variadic_fn`, `lookup`. Important impl blocks include `ParseCallbacks for RemovePrefixParseCallback`, `ParseCallbacks for PrefixLinkNameParseCallback`, `ParseCallbacks for EnumVariantRename`, `ParseCallbacks for StructFieldRename`, `ParseCallbacks for BlocklistedTypeImplementsTrait`, `ParseCallbacks for FieldVisibility`, `ParseCallbacks for TypeVisibility`, `ParseCallbacks for WrapAsVariadicFn`, `ParseCallbacks for OperatorRename`.

## Control Flow
Control starts in the test functions or public helpers, configures bindgen or quickcheck state, and then validates generated behavior. Pattern matching dispatches over callback names, discovered item kinds, declaration variants, or CLI options.

## Dependencies
Rust dependencies visible in this file are `bindgen::callbacks::*`, `bindgen::FieldVisibilityKind`. It depends on bindgen's public builder and callback APIs.

## Integration Points
`sources/rust-bindgen/bindgen-tests/tests/parse_callbacks/mod.rs` is compiled as part of bindgen's Rust test support. It integrates by either registering parse callbacks with bindgen, generating synthetic C headers, or exposing a command-line/test entry point for the quickchecking harness.

## Risks
The test code intentionally panics on unexpected callback names or generation failures, which is useful for tests but not reusable library behavior.

## Test/Build Signals
Successful compilation of the test crate is the primary signal for this support file.
