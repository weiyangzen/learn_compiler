# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/main.rs

## Purpose

`main.rs` is the CLI entry point for the intrinsic-test generator.

## Important APIs/Data Structures

Important functions are `main` and `run`. `main` initializes logging, parses `Cli`, converts it to `ProcessedCli`, chooses `ArmArchitectureTest` or `X86ArchitectureTest` by target prefix, and rejects unsupported targets.

## Control Flow

After architecture selection, `run` logs phases and calls `generate_c_file` then `generate_rust_file` on the architecture implementation.

## Dependencies

Dependencies are `log`, `pretty_env_logger`, Clap parsing, `ArmArchitectureTest`, `X86ArchitectureTest`, and the `SupportedArchitectureTest` trait.

## Integration Points

It integrates all common and architecture-specific modules into a single binary that transforms metadata input files into generated comparison test projects.

## Risks

Risks include target-prefix matching with bitwise `|` instead of short-circuit `||` in the ARM condition, unsupported target panics, and generation side effects in the current working directory.

## Test/Build Signals

Build/test signals are successful CLI invocation for ARM/AArch64/x86 targets and creation of both C and Rust generated output trees.
