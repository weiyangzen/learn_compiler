# Research: sources/rust-clippy/tests/ui/iter_over_hash_type.rs

## Purpose
This UI test exercises `clippy::iter_over_hash_type` coverage for iter over hash type scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::iter_over_hash_type
- Functions: main
- API families used: iterator adapters, collection APIs, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![feature(rustc_private)]; #![warn(clippy::iter_over_hash_type)]
- Imports: std::collections::{HashMap, HashSet}
- Compiletest directives: aux-build:proc_macros.rs
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_over_hash_type, allowing the harness to run the focused scenario without external setup.
- It also integrates with proc-macro span fixtures referenced directly by the source.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 90 lines, 2170 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: aux-build:proc_macros.rs.
- Lint levels are declared with crate attributes, including #![feature(rustc_private)]; #![warn(clippy::iter_over_hash_type)].
- Inline comments mark expected behavior, including: shouldn't fire; should not lint, this comes from an external crate.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
