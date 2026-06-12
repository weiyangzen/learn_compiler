# Research: sources/rust/compiler/rustc_target/Cargo.toml

## Purpose
This manifest declares the `rustc_target` compiler crate, which holds target specifications, ABI/calling-convention logic, inline assembly register descriptions, and target-feature metadata.

## Important APIs/Data Structures
- Package metadata: `name = "rustc_target"`, `version = "0.0.0"`, `edition = "2024"`.
- External dependencies include `bitflags`, `object`, `schemars`, `serde`, `serde_derive`, `serde_json`, `serde_path_to_error`, and `tracing`.
- Internal dependencies include `rustc_abi`, `rustc_data_structures`, `rustc_error_messages`, `rustc_fs_util`, `rustc_macros`, `rustc_serialize`, and `rustc_span`.

## Control Flow
Cargo uses this manifest to compile target metadata and support code into the compiler workspace. The tidy comments delimit the alphabetized dependency list expected by repository tooling.

## Dependencies
The manifest reflects the crate's duties: object-file format handling, JSON target specs, schema generation/serialization, compiler diagnostics, target ABI data, span symbols, and rustc-specific macros.

## Integration Points
`rustc_target` is consumed by session setup, codegen, ABI lowering, inline assembly validation, target spec loading, and feature gating. The asm files in this work item are compiled as part of this crate.

## Risks
- Dependency ordering is checked by tidy.
- Feature changes to `object`, `serde`, or schema crates can affect target-spec parsing and serialization.
- Internal dependency changes can ripple through many rustc crates because target data is foundational.

## Test/Build Signals
Successful workspace compilation is the baseline signal. Additional coverage comes from target-spec tests, ABI tests, inline-asm tests, JSON target loading tests, and tidy dependency checks.
