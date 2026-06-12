# Research: sources/rust-clippy/tests/ui/items_after_test_module/after_proc_macros.rs

## Purpose
This UI test exercises Clippy behavior around module item ordering around statements or test modules in after proc macros scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Functions: f
- API families used: macros

## Control Flow
- The file is organized around f, each acting as a compile-time fixture rather than a runtime unit test.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Compiletest directives: check-pass; aux-build:../auxiliary/proc_macros.rs
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- It also integrates with proc-macro span fixtures referenced directly by the source.
- Module declarations such as tests define local integration boundaries for item ordering and name resolution.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 12 lines, 173 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: check-pass; aux-build:../auxiliary/proc_macros.rs.
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
