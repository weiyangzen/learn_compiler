# Research: sources/rust-clippy/tests/ui/from_over_into_unfixable.rs

## Purpose
This UI test exercises `clippy::from_over_into` coverage for from over into unfixable scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::from_over_into
- Functions: into, main
- Structs: InMacro, WeirdUpperSelf, ContainsVal, Lval, Rval
- Impl blocks: Into<InMacro> for String, Into<WeirdUpperSelf> for &'static [u8], Into<u8> for ContainsVal, Into<Rval<Self>> for Lval<T>
- Macros: in_macro
- API families used: conversion traits/APIs, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::from_over_into)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::from_over_into, allowing the harness to run the focused scenario without external setup.

## Risks
- Marked as an unfixable UI case; suggestion applicability and span selection are intentionally fragile.
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 53 lines, 786 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::from_over_into)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
