# Research: sources/rust/tests/ui/rust-2024/safe-outside-extern.rs
## Purpose
This listed file exercises Rust 2024 edition migration, keyword, prelude, unsafe, and lexical behavior for `safe-outside-extern`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- trait `Foo`
- impl block
- type `FnPtr`
- static `LOL`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 6.
- Source size: 23 line(s), 777 byte(s), from the listed file only.
