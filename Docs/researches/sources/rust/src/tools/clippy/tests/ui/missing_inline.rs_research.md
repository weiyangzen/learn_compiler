# Research: sources/rust/src/tools/clippy/tests/ui/missing_inline.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_inline_in_public_items` lint through focused positive and negative UI cases for missing inline in public items behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_inline.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 107 lines and 6 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_inline_in_public_items`.
- Crate attributes/directives: `warn(clippy::missing_inline_in_public_items); crate_type = "dylib"; allow(dead_code, non_snake_case)`.
- Local definitions: struct `Foo`, struct `PubFoo`, struct `S`, enum `FooE`, enum `PubFooE`, trait `Bar`, trait `PubBar`, trait `Foo`, fn `foo`, fn `pub_foo`, fn `pub_foo_inline`, fn `pub_foo_inline_always`, fn `pub_foo_no_inline`, fn `Bar_a`, fn `Bar_b`, fn `PubBar_a`, fn `PubBar_b`, fn `PubBar_c`, and 5 more.
- Notable APIs and syntax under test: `module`, `unsafe`.

## Control Flow
- Execution is organized around fn `foo`, fn `pub_foo`, fn `pub_foo_inline`, fn `pub_foo_inline_always`, fn `pub_foo_no_inline`, fn `Bar_a`, fn `Bar_b`, fn `PubBar_a`, fn `PubBar_b`, fn `PubBar_c` and 5 more functions.
- Local types (struct `Foo`, struct `PubFoo`, struct `S`, enum `FooE`, enum `PubFooE`, trait `Bar`, trait `PubBar`, trait `Foo`) provide receiver, trait, enum, or data-shape coverage for the lint.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `6` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_inline_in_public_items`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_inline.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `missing_inline_in_public_items` diagnostics at 6 annotated location(s).
