# Research: sources/rust/tests/ui/pin-ergonomics/pin_v2-attr.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pin_v2-attr.rs`.

## Important APIs/Data Structures
- Local declarations: `function method`, `function method_with_body`, `function f`, `function extern_fn`, `function main`, `struct Struct`, `struct fields`, `enum Enum`, `enum Foo`, `enum variants`, `union Union`, `trait Trait`, `trait methods`, `trait aliases`, `trait TraitAlias`, `trait impl`, `impl blocks`, `impl Struct`, and 12 more.
- Imports/external crates: `extern crate alloc;`, `use std::pin::Pin;`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![feature(where_clause_attrs)]`, `#![feature(trait_alias)]`, `#![feature(extern_types)]`, `#![feature(associated_type_defaults)]`, `#![feature(fn_delegation)]`, `#![feature()]`, `#![allow(incomplete_features)]`.
- Pin-related surface: `Pin`.

## Control Flow
- Execution or type-checking enters through `f`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 2 match expressions, 1 macros, 4 pattern alternations, 1 range patterns/operators, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Rust dependencies are declared in-source through `extern crate alloc;`, `use std::pin::Pin;`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 38 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pin_v2-attr.rs` (or the corresponding UI-test shard in the Rust test harness).
