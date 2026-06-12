# Research: sources/rust/tests/ui/uniform-paths/basic-nested.rs

## Purpose

`sources/rust/tests/ui/uniform-paths/basic-nested.rs` is a rustc UI test focused on uniform path resolution across modules, macros, and crates. It provides positive run-pass coverage for the source pattern named by `basic-nested.rs`. The file-level comments state the scenario as: This test is similar to `basic.rs`, but nested in modules.

## Important APIs/Data Structures

Important declared items are `mod foo`, `mod test`, `struct Foo`, `mod std`, `struct io`, `mod bar`, `fn std`, `fn main`. Imports and external crate hooks are `test::Foo`, `::std::io as std_io`, `self::std::io as local_io`, `std::io`, `std::io`, `std::io`, `io::stdout`. The source also exercises `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `mod foo`, `mod test`, `struct Foo`, `mod std`, `struct io`, `mod bar`, plus 2 more. The expected end state is successful compilation and execution.

## Dependencies

Edition directives: `edition:2018`. Source-level dependencies include `test::Foo`, `::std::io as std_io`, `self::std::io as local_io`, `std::io`, `std::io`, `std::io`, `io::stdout`. Nightly feature gates appear in crate attributes: `decl_macro`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/uniform-paths/basic-nested.rs`. Compiletest reads the directives (`run-pass`, `edition:2018`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for uniform path resolution across modules, macros, and crates.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `run-pass`, `edition:2018`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/uniform-paths/basic-nested.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
