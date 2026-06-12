# Research: sources/rust/tests/ui/pub/pub-ident-fn-2.rs
## Purpose
This file is a visibility and public interface UI test for `pub ident fn 2`. It records compiler behavior for this focused source fixture.

## Important APIs/Data Structures
- declares `bar`
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration.
- Primary callable bodies include: `bar`, `main`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.

## Test/Build Signals
- Directive signal: `//@ run-rustfix`
- Inline diagnostic expectation: `//~^ ERROR missing `fn` for function definition`
- Source size: 10 lines; non-comment Rust tokens are present in this listed file only.
