# Research: sources/rust/src/tools/rustfmt/tests/source/file-lines-item.rs

## Purpose
File-lines fixture that exercises rustfmt formatting over selected line ranges and item boundaries.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `impl Drop`, `fn drop`, `impl Bar`. Rustfmt option markers: `file_lines: [{"file":"tests/source/file-lines-item.rs","range":[6,8]}]`. Fixture metrics: 21 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `drop`; conditional or loop syntax exercises block layout.

## Dependencies
use imports: `foo::{c, b, a}`, `bar`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `file-lines-item.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `file_lines: [{"file":"tests/source/file-lines-item.rs","range":[6,8]}]`.
