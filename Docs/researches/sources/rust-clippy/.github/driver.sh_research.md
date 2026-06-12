# Research: sources/rust-clippy/.github/driver.sh

## Purpose
Exercises `clippy-driver` sysroot handling, rustc passthrough behavior, and a representative lint diagnostic in CI.

## Important APIs/data structures
Uses `OS` to set platform library path variables. Tests `clippy-driver --print sysroot`, `--sysroot`, arg files, `SYSROOT`, `cargo-clippy`, `--rustc`, and diagnostic comparison for `tests/ui/char_lit_as_u8.rs`.

## Control flow
The script computes rustc sysroot, configures dynamic library path, runs assertions with `test` and `diff`, compiles small generated files, normalizes one stderr line from Clippy output, and compares driver-as-rustc behavior to rustc.

## Dependencies
Depends on built debug binaries, rustc, shell process substitution, platform path handling, and existing UI stderr baselines.

## Integration points
Invoked from Clippy PR and merge-queue workflows after building Clippy. It validates the binary users actually run.

## Risks
Platform-specific environment handling can break on new runners. Diagnostic output changes require updating expected stderr or normalization.

## Test/build signals
All `test` and `diff` commands passing indicate sysroot resolution, arg-file handling, lint emission, and rustc passthrough behavior remain compatible.
