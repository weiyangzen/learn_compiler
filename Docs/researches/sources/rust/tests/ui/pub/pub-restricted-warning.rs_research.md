# Research: sources/rust/tests/ui/pub/pub-restricted-warning.rs
## Purpose
This file is a visibility and public interface UI test for `pub restricted warning`. It expected to type-check successfully.

## Important APIs/Data Structures
- declares `Foo`
- declares `bar`
- declares `NestedFoo`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `bar`, `main`.

## Dependencies
- attribute `#![allow(dead_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Inline diagnostic expectation: `//~^ WARNING type `Foo` is more private than the item `outer::inner::bar` [private_interfaces]`
- Inline diagnostic expectation: `//~^ WARNING type `NestedFoo` is more private than the item `nested::inner::bar` [private_interfaces]`
- Source size: 25 lines; non-comment Rust tokens are present in this listed file only.
