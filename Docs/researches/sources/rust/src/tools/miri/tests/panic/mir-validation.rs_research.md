# Research: sources/rust/src/tools/miri/tests/panic/mir-validation.rs

## Purpose

Miri panic/diagnostic test for mir-validation.rs. It intentionally triggers a panic, validation failure, or UB-adjacent panic path so stderr normalization and panic reporting stay stable.

## Important APIs/Data Structures

- Important local functions: `main`.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- Local functions visible in this file: `main`.

## Dependencies

- Rust imports include `use core::intrinsics::mir::*`.
- Relies on compiletest stderr baselines and Miri panic/UB diagnostics rather than normal successful program output.

## Integration Points

- Integrated as a Miri panic test where expected stderr is part of the contract; normalization directives keep paths, line numbers, and host details stable.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- The expected failure mode is the test contract; changing the operation may require updating stderr baselines or error annotations.

## Test/Build Signals

- Compiletest directives: `//@rustc-env:RUSTC_ICE=0`; `//@normalize-stderr-test: "\n +[0-9]+:.+" -> ""`; `//@normalize-stderr-test: "\n +at .+" -> ""`; `//@normalize-stderr-test: "\n +\[\.\.\. omitted [0-9]+ frames? \.\.\.\].*" -> ""`; `//@normalize-stderr-test: "\n[ =]*note:.*" -> ""`; `//@normalize-stderr-test: "DefId\([^()]*\)" -> "DefId"`; `//@normalize-stderr-test: "/rustc-dev/[^/]*/" -> ""`; `//@ignore-host: windows`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/panic/mir-validation.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/panic/mir-validation.stderr`.
- The file is expected to fail or panic in a controlled way rather than complete silently.
