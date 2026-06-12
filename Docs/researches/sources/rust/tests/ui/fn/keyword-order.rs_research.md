# Research: sources/rust/tests/ui/fn/keyword-order.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `keyword-order`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
The file is mostly an expression-level or attribute-level UI fixture, with no durable user-defined data structure beyond the crate entry points.

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path; async lowering is part of the checked behavior; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/keyword-order.rs`; paired stderr baseline `sources/rust/tests/ui/fn/keyword-order.stderr`; edition coverage 2018

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ edition:2018

Representative diagnostic markers: //~ ERROR `default` is not followed by an item; //~^ ERROR expected item, found keyword `pub`
