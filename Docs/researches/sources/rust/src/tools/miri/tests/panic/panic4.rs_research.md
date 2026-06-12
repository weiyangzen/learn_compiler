# Research: sources/rust/src/tools/miri/tests/panic/panic4.rs

## Purpose

Miri panic/diagnostic test for panic4.rs. It intentionally triggers a panic, validation failure, or UB-adjacent panic path so stderr normalization and panic reporting stay stable.

## Important APIs/Data Structures

- Important local functions: `main`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Local functions visible in this file: `main`.

## Dependencies

- Relies on compiletest stderr baselines and Miri panic/UB diagnostics rather than normal successful program output.

## Integration Points

- Integrated as a Miri panic test where expected stderr is part of the contract; normalization directives keep paths, line numbers, and host details stable.

## Risks

- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.

## Test/Build Signals

- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/panic/panic4.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/panic/panic4.stderr`.
- The file is expected to fail or panic in a controlled way rather than complete silently.
- In-file validation points include `core::panic!("{}-panicking from libcore", 42);`.
