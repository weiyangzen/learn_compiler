# Research: sources/rust/tests/ui/enum-discriminant/auxiliary/discr-foreign-dep.rs

## Purpose
This UI test checks enum discriminant type checking, const evaluation, representation constraints, overflow, and invalid references in discriminant values. The file-specific focus is `discr-foreign-dep.rs` (discr foreign dep).

## Important APIs/Data Structures
- Types/traits/unions: `Foo`.
- Attributes/directives in code: `derive`, `default`.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates enum layout rules, const evaluation, discriminant type checking, representation attributes, overflow checking, and diagnostics.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- const-eval and enum layout changes can alter overflow timing or diagnostic locations.

## Test/Build Signals
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 7 line(s), so review should focus on the local regression rather than broad project behavior.
