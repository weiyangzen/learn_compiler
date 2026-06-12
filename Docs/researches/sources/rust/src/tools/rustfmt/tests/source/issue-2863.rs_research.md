# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2863.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `type F`, `impl Trait`, `type IntoIter`, `type Item`, `fn foo`, `type Bar`, `fn foo1`, `type FooBar`, `fn foo2`, `fn foo3`, `const SomeConst`, `fn foo4`, `fn foo5`, `type FoooooBar`, `fn foo6`, `fn foo7`, plus 4 more. Rustfmt option markers: `reorder_impl_items: true`. Fixture metrics: 25 lines, 3 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo`, `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, plus 1 more; conditional or loop syntax exercises block layout.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-2863.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `reorder_impl_items: true`.
