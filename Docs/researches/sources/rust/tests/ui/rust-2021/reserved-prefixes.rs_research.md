# Research: sources/rust/tests/ui/rust-2021/reserved-prefixes.rs
## Purpose
This listed file exercises Rust 2021 edition migration, prelude collision, keyword, panic, and reserved-prefix behavior for `reserved-prefixes`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- macro `demo2`
- macro `demo3`
- macro `demo4`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- The test emits text through standard I/O macros or `Write`, making output ordering and pipe behavior relevant.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition:2021`.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition:2021`.
- Inline diagnostic expectation markers: 9.
- Source size: 36 line(s), 918 byte(s), from the listed file only.
