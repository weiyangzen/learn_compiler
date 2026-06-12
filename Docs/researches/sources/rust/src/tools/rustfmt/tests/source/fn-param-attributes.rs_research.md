# Research: sources/rust/src/tools/rustfmt/tests/source/fn-param-attributes.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn foo`, `fn foo_b`, `fn add`, `struct NamedSelfRefStruct`, `impl NamedSelfRefStruct`, `struct MutStruct`, `impl MutStruct`, `fn main`, `fn bar`, `fn abc`, `fn really_really_really_loooooooooooooooooooong`. Conditional forms present: `#[cfg(something)]`, `#[cfg(foo)]`, `#[cfg_attr(something, cfg(nothing))]`, `#[cfg(some_even_longer_config_feature_that_keeps_going_and_going_and_going_forever_and_ever_and_ever_on_and_on)]`. Fixture metrics: 57 lines, 6 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
`main` is the primary fixture entry point; named functions include `foo`, `foo_b`, `add`, `main`, `bar`, `abc`, `really_really_really_loooooooooooooooooooong`; closures are embedded in expressions or calls.

## Dependencies
conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn-param-attributes.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration. Contains in-file test functions: `abc`.
