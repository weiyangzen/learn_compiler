# Research: sources/rust/tests/ui/conditional-compilation/cfg_accessible.rs

## Purpose
This Rust UI test covers conditional compilation parsing, validation, and name resolution. It is a diagnostic regression fixture centered on `main`, `ExistingPublic`, `ExistingPrivate`, `Trait`, `Enum` and expects diagnostics such as `cannot find`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `ExistingPublic`, `ExistingPrivate`, `Trait`, `Enum`, `ExistingResolved`, `ExistingResolvedVariant`, `NonExistingPrivate`, `AccessibleExpanded`, `AccessibleTraitAssoc`, `Assoc`.
- Constants and statics: No named items in this category.
- Macro definitions: `generate_accessible_expanded`.
- Conditional-compilation expressions and attributes: No named items in this category.

## Control Flow
The compiler evaluates `cfg` and `cfg_attr` predicates before or during parsing/name resolution, so the interesting paths are item inclusion, attribute expansion, and validation of malformed predicates rather than ordinary runtime execution.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; nightly feature gates: cfg_accessible; rustc cfg/cfg_attr parser, evaluator, and name resolver.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `edition:2015`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `cannot find`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; cfg parser recovery and early attribute expansion are span-sensitive.

## Test/Build Signals
Compiletest directives: `edition:2015`. Feature gates: `cfg_accessible`. Expected errors: 1 unique diagnostic tokens, including `cannot find`.
