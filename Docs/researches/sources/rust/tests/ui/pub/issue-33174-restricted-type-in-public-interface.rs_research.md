# Research: sources/rust/tests/ui/pub/issue-33174-restricted-type-in-public-interface.rs
## Purpose
This file is a visibility and public interface UI test for `issue 33174 restricted type in public interface`. It expected to type-check successfully.

## Important APIs/Data Structures
- declares `Snail`
- declares `Turtle`
- declares `Tortoise`
- declares `Shell`
- declares `Helix_pomatia`
- declares `Dermochelys_coriacea`
- declares `Testudo_graeca`
- declares `main`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `main`.

## Dependencies
- attribute `#![allow(non_camel_case_types)] // genus is always capitalized`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Inline diagnostic expectation: `//~^ WARNING type `Snail` is more private than the item `Helix_pomatia``
- Inline diagnostic expectation: `//~^ WARNING type `Turtle` is more private than the item `Dermochelys_coriacea``
- Inline diagnostic expectation: `//~^ WARNING type `Tortoise` is more private than the item `Testudo_graeca``
- Source size: 24 lines; non-comment Rust tokens are present in this listed file only.
