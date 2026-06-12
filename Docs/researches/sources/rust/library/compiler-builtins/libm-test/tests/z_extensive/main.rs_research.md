# Research: sources/rust/library/compiler-builtins/libm-test/tests/z_extensive/main.rs

## Purpose

Provides the binary entry point for the extensive test suite. It cleanly handles builds with and without MPFR support.

## Important APIs/Data Structures

The file has two `main` definitions under cfg gates. Without `build-mpfr`, `main` prints that multiprecision is not enabled and exits. With `build-mpfr`, it declares `mod run` and calls `run::run()`.

## Control Flow

Compilation selects one branch based on the feature. The non-MPFR branch avoids linking the extensive runner. The MPFR branch delegates all registration, parallel execution, and progress reporting to `run.rs`.

## Dependencies

The only local dependency is the sibling `run.rs` module under `build-mpfr`. The behavior also depends on Cargo feature selection for `build-mpfr`.

## Integration Points

This is the executable wrapper for extensive MPFR tests. It is intentionally small so configuration and execution remain in `run.rs` while feature absence still produces a clear message.

## Risks

If users expect extensive tests but omit `build-mpfr`, the binary exits without running them. There is no additional argument validation here; all runner behavior is delegated.

## Test/Build Signals

The observable signal without MPFR is the stderr skip message. With MPFR, any build or runtime signal comes from `tests/z_extensive/run.rs`.
