# Research: sources/rust/library/compiler-builtins/builtins-test-intrinsics/Cargo.toml

## Purpose

This manifest defines a specialized no-std test crate that verifies `compiler-builtins` exports required unmangled intrinsic symbols. It is intentionally excluded from the main workspace because it needs features opposite to normal tests.

## Important APIs/Data Structures

The crate depends on `compiler_builtins` through `../builtins-shim` with `compiler-builtins` and `unmangled-names` enabled, plus a local `panic-handler`. ARM bare/Linux-style test dependencies use `utest`, `utest-cortex-m-qemu`, and `utest-macros` from the `japaric/utest` Git repository. Feature `c` forwards to `compiler_builtins/c`.

## Control Flow

Cargo builds this crate separately from the workspace. Its profiles force `panic = "abort"` in dev and release. Target-specific dev-dependencies are only active for ARM Linux targets without GNU or musl environments.

## Dependencies

Dependencies include the shim compiler-builtins crate, the local panic handler, and optional ARM QEMU test infrastructure. The manifest depends on the excluded-crate setup in the root workspace to avoid feature conflicts.

## Integration Points

It integrates with `builtins-test-intrinsics/src/main.rs` for link-time intrinsic coverage and with the ARM AEABI memory tests under `tests/`. CI or manual scripts can build it with target-specific configuration emitted by its build script.

## Risks

The `mem` feature FIXME means AEABI memory tests may need feature adjustment to cover all memory symbols. Because this crate enables unmangled symbols, pulling it into the main workspace could cause duplicate symbol conflicts. Git-based dev-dependencies may also introduce availability or revision risks.

## Test/Build Signals

A successful build of this crate is itself a link-time signal that required intrinsics are provided. ARM test runs through QEMU provide runtime signals for AEABI memory routines. Build failures often indicate missing symbols, wrong target cfg emission, or feature mismatch.
