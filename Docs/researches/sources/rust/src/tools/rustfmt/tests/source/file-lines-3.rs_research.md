# Research: sources/rust/src/tools/rustfmt/tests/source/file-lines-3.rs

## Purpose
File-lines fixture that exercises rustfmt formatting over selected line ranges and item boundaries.

## Important APIs/Data Structures
Declared Rust items: `fn floaters`. Rustfmt option markers: `file_lines: [{"file":"tests/source/file-lines-3.rs","range":[4,8]},{"file":"tests/source/file-lines-3.rs","range":[10,15]}]`. Fixture metrics: 29 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `floaters`; match expressions provide branch-formatting coverage; conditional or loop syntax exercises block layout.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `file-lines-3.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `file_lines: [{"file":"tests/source/file-lines-3.rs","range":[4,8]},{"file":"tests/source/file-lines-3.rs","range":[10,15]}]`.
