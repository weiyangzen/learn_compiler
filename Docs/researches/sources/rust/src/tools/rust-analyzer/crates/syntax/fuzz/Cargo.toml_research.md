# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/fuzz/Cargo.toml

## Purpose
This manifest defines a separate `syntax-fuzz` crate for fuzzing syntax parsing and incremental reparsing.

## Important APIs/Data Structures
The package is marked `publish = false`, uses edition 2024 and Rust 1.85, and sets `package.metadata.cargo-fuzz = true`. It defines two fuzz binaries: `parser` and `reparse`.

## Control Flow
Cargo-fuzz builds the listed binaries from `fuzz_targets/parser.rs` and `fuzz_targets/reparse.rs`. The `[workspace] members = ["."]` section isolates the fuzz crate from the parent workspace.

## Dependencies
The fuzz crate depends on the local `syntax` crate and `libfuzzer-sys = "0.4.5"`.

## Integration Points
The manifest wires fuzz harnesses to syntax crate fuzz helper APIs. It is intentionally workspace-isolated so fuzzing does not interfere with normal rust-analyzer workspace resolution.

## Risks
The fuzz crate pins a newer edition and rust-version than some surrounding crates may use, so toolchain compatibility matters. Since it depends on local `syntax`, API changes in `syntax::fuzz` can break harness compilation.

## Test/Build Signals
Useful signals are successful `cargo fuzz build parser` and `cargo fuzz build reparse`, plus actual fuzz runs finding no crashes or invariant failures over time.
