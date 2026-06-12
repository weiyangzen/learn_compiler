# Research: sources/rust/src/tools/rustfmt/tests/source/file-lines-6.rs

## Purpose
File-lines fixture that exercises rustfmt formatting over selected line ranges and item boundaries.

## Important APIs/Data Structures
Declared Rust items: `struct A`, `mod foo`, `fn bar`, `fn baz`. Rustfmt option markers: `file_lines: [{"file":"tests/source/file-lines-6.rs","range":[9,10]}]`. Fixture metrics: 18 lines, 4 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `bar`, `baz`.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `file-lines-6.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `file_lines: [{"file":"tests/source/file-lines-6.rs","range":[9,10]}]`.
