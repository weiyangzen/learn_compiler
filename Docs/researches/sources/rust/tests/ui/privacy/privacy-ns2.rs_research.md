# Research: sources/rust/tests/ui/privacy/privacy-ns2.rs

## Purpose
This privacy and visibility UI test exercises visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/privacy-ns2.rs`.

## Important APIs/Data Structures
- Local declarations: `function Bar`, `function test_single1`, `function test_list1`, `function test_single2`, `function test_list2`, `function test_unused3`, `function test_single3`, `function test_list3`, `function main`, `struct Baz`, `struct or`, `trait Bar`, `type alias namespaces`, `type alias was`, `module foo1`, `module foo2`, `module foo3`.
- Imports/external crates: `use foo1::Bar;`, `use foo1::{Bar,Baz};`, `use foo2::Bar;`, `use foo2::{Bar,Baz};`, `use foo3::Bar; //~ ERROR 'Bar' is private`, `use foo3::{Bar,Baz}; //~ ERROR 'Bar' is private`.
- Crate attributes/features: `#![allow(dead_code)]`, `#![allow(unused_imports)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ edition:2015.
- Rust dependencies are declared in-source through `use foo1::Bar;`, `use foo1::{Bar,Baz};`, `use foo2::Bar;`, `use foo2::{Bar,Baz};`, `use foo3::Bar; //~ ERROR 'Bar' is private`, `use foo3::{Bar,Baz}; //~ ERROR 'Bar' is private`.

## Integration Points
- Connects to name resolution, effective visibility computation, private-in-public checks, reexports, constructor privacy, and cross-crate metadata loading.

## Risks
- Because this is a privacy and visibility UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ edition:2015`.
- Found 6 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/privacy-ns2.rs` (or the corresponding UI-test shard in the Rust test harness).
