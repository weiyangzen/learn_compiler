# Research: sources/rust-bindgen/bindgen-cli/main.rs

## Purpose
Implements the `bindgen` command-line entry point: parse flags into a builder/output sink, generate bindings, and write them to the selected destination.

## Important APIs/Data Structures
Uses `bindgen::builder_from_flags`, optional `bindgen::clang_version`, `env_logger::init`, `log::info!`, `Builder::generate`, `Bindings::write`, and process exit codes.

## Control Flow
`main` initializes logging when enabled, calls `builder_from_flags(env::args())`, optionally logs libclang version, installs a panic hook that prints verbose guidance, generates bindings, clears the hook, and writes output. Argument parsing or generation failures print to stderr and exit with status 1.

## Dependencies
Depends on the bindgen library's CLI feature surface plus optional logging dependencies controlled by Cargo features.

## Integration Points
This file is the user-facing binary configured by `bindgen-cli/Cargo.toml` and covered by CI help/version/completion smoke tests.

## Risks
The custom panic hook is only active during generation and captures `verbose`; logging-only clang checks are compiled out without the feature; generation errors are collapsed to a short stderr message and exit code.

## Test/Build Signals
`cargo run -- --help`, `cargo run -- --version`, `cargo run -- --generate-shell-completions=bash`, and normal binding-generation invocations validate this entry point.
