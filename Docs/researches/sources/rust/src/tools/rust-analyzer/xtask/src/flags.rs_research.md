# Research: sources/rust/src/tools/rust-analyzer/xtask/src/flags.rs

## Purpose
This file defines `xtask` command-line flags using `xflags` and contains the generated command structs plus helper methods that translate flags into operational options.

## Important APIs/Data Structures
Top-level generated types include `Xtask`, `XtaskCmd`, and subcommand structs such as `Install`, `Dist`, `Metrics`, and `Codegen`. Manual enums include `PgoTrainingCrate`, `CodegenType`, `MeasurementType`, and `Malloc`.

## Control Flow
The `xflags!` block defines CLI syntax. Generated code parses environment args. `FromStr` impls parse PGO crate specs, codegen type names, and metric names. Helper methods on `Install` decide whether to install server, client, or proc-macro server. `Dist::allocator` maps allocator flags to `Malloc`.

## Dependencies
It depends on `xflags`, `std::fmt`, `std::str::FromStr`, and option structs from `install.rs`.

## Integration Points
`main.rs` dispatches on `XtaskCmd`. `codegen.rs`, `install.rs`, `dist.rs`, `metrics.rs`, and `pgo.rs` consume the flag types.

## Risks
The generated section must be regenerated with `UPDATE_XFLAGS=1 cargo build` after CLI changes. Conflicting allocator flags are resolved by priority rather than rejected. String values for codegen and metrics are part of user-facing CLI compatibility.

## Test/Build Signals
Builds validate generated code. CLI behavior can be checked with `cargo xtask --help` and subcommand-specific dry/check modes.
