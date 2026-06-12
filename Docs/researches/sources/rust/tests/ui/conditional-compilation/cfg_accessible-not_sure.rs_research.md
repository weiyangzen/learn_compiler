# Research: sources/rust/tests/ui/conditional-compilation/cfg_accessible-not_sure.rs

## Purpose
This Rust UI test covers conditional compilation parsing, validation, and name resolution. It is a diagnostic regression fixture centered on `existing`, `main`, `Struct`, `Union`, `Enum`, `Trait` and expects diagnostics such as `not sure`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `existing`, `main`.
- Local types, traits, aliases, or unions: `Struct`, `Union`, `Enum`, `Trait`, `AssocType`, `TypeAlias`, `ForeignType`.
- Constants and statics: `A`, `B`, `C`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `dyn Trait`.
- Conditional-compilation expressions and attributes: No named items in this category.

## Control Flow
The compiler evaluates `cfg` and `cfg_attr` predicates before or during parsing/name resolution, so the interesting paths are item inclusion, attribute expansion, and validation of malformed predicates rather than ordinary runtime execution.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; nightly feature gates: extern_types, cfg_accessible; rustc cfg/cfg_attr parser, evaluator, and name resolver.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `revisions: edition2015 edition2021`, `[edition2015] edition: 2015`, `[edition2021] edition: 2021`. Revision-specific expectations are used for `edition2015`, `edition2021`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `not sure`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; cfg parser recovery and early attribute expansion are span-sensitive.

## Test/Build Signals
Compiletest directives: `revisions: edition2015 edition2021`, `[edition2015] edition: 2015`, `[edition2021] edition: 2021`. Feature gates: `extern_types`, `cfg_accessible`. Expected errors: 1 unique diagnostic tokens, including `not sure`.
