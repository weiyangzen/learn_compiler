# Research: sources/rust/src/tools/miri/tests/panic/panic1.rs

## Purpose

Miri panic/diagnostic test for panic1.rs. It intentionally triggers a panic, validation failure, or UB-adjacent panic path so stderr normalization and panic reporting stay stable.

## Important APIs/Data Structures

- Important local functions: `main`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Local functions visible in this file: `main`.

## Dependencies

- Relies on compiletest stderr baselines and Miri panic/UB diagnostics rather than normal successful program output.

## Integration Points

- Integrated as a Miri panic test where expected stderr is part of the contract; normalization directives keep paths, line numbers, and host details stable.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.
- Isolation is disabled for this test, so host interaction assumptions must remain narrow and deterministic.

## Test/Build Signals

- Compiletest directives: `//@rustc-env: RUST_BACKTRACE=1`; `//@compile-flags: -Zmiri-disable-isolation`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/panic/panic1.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/panic/panic1.stderr`.
- The file is expected to fail or panic in a controlled way rather than complete silently.
- In-file validation points include `std::panic!("panicking from libstd");`.
