# Research: sources/rust/src/tools/clippy/tests/ui/linkedlist.rs

## Purpose
This fixture verifies `linkedlist` warnings for `std`/`alloc` `LinkedList` in locals, arguments, returns, aliases, traits, and public API exemptions.

## Important APIs/Data Structures
Primary lint surface: `clippy::linkedlist`, `clippy::needless_pass_by_value`. Functions include `foo`, `test`, `test_ret`, `test_local_not_linted`, `pub_test`, `pub_test_ret`, `main`. Types include structs `Bar`, enums none, and traits `Foo`. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 2, `while` 0, `loop` 0). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `alloc::collections::linked_list::LinkedList`, `extern crate alloc`. requires feature gates `associated_type_defaults`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
nightly feature gates make behavior sensitive to compiler feature availability.

## Test/Build Signals
62 source lines; lint attributes mention `clippy::linkedlist`, `clippy::needless_pass_by_value`; no special compiletest directive beyond inline lint attributes.
