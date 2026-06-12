# Research: sources/rust/tests/ui/duplicate/inherent-impls-overlap-check/overlap.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `overlap.rs` (overlap). It carries expected diagnostics such as `ERROR duplicate definitions with name `hello``, `ERROR duplicate definitions with name `hello2``, `ERROR duplicate definitions with name `bar``, plus 2 more.

## Important APIs/Data Structures
- Types/traits/unions: `Foo`, `Foo2`, `Foo3`, `Bar`, `A`, `B`.
- Functions/methods: `bar`, `hello2`, `baz`, `hello3`, `foo`, `bar2`, `main`.
- Impl blocks of interest: `Foo`, `Foo2`, `Foo3`, `Bar<A>`, `Bar<B>`.
- Expected diagnostics: `ERROR duplicate definitions with name `hello``, `ERROR duplicate definitions with name `hello2``, `ERROR duplicate definitions with name `bar``, `ERROR duplicate definitions with name `hello3``, `ERROR duplicate definitions with name `bar2``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 5 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `repeat`.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Compiletest directives visible in the source: `proc-macro: repeat.rs`.
- Expected diagnostics are part of the pass condition: 5 marker(s) are present.
- The source has 71 line(s), so review should focus on the local regression rather than broad project behavior.
