# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/mod.rs

## Purpose

`common/mod.rs` is the shared orchestration layer for intrinsic-test generation.

## Important APIs/Data Structures

It declares public modules `argument`, `cli`, `constraint`, `intrinsic`, and `intrinsic_helpers`, private generator modules, trait `SupportedArchitectureTest`, and helper `manual_chunk`.

## Control Flow

The trait provides default `generate_c_file` and `generate_rust_file` methods. They create output directories, split intrinsics by available parallelism, write C wrappers in parallel, create a generated Rust workspace, and write each module crate with `lib.rs`, `Cargo.toml`, and `build.rs`.

## Dependencies

Dependencies are `rayon`, file I/O, common generator functions, `ProcessedCli`, `Intrinsic`, and `IntrinsicTypeDefinition`.

## Integration Points

Architecture modules implement this trait to plug in metadata parsing, platform headers, Rust cfgs, definitions, and compiler flags while reusing the same generation pipeline.

## Risks

Risks include `unwrap` panics on file operations, chunk size behavior when there are zero intrinsics, parallel output errors being collected late, and generated path assumptions.

## Test/Build Signals

Build/test signals are populated `c_programs` and `rust_programs` directories, workspace member counts matching chunk counts, and generated crates compiling and running tests.
