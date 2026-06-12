# Research: sources/rust/src/tools/miri/tests/panic/transmute_fat2.rs

## Purpose

Miri panic/diagnostic test for transmute_fat2.rs. It intentionally triggers a panic, validation failure, or UB-adjacent panic path so stderr normalization and panic reporting stay stable.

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

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.

## Test/Build Signals

- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/panic/transmute_fat2.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/panic/transmute_fat2.stderr`.
- The file is expected to fail or panic in a controlled way rather than complete silently.
