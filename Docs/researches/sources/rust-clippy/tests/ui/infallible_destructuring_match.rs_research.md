# Research: sources/rust-clippy/tests/ui/infallible_destructuring_match.rs

## Purpose
This UI test exercises `clippy::let_and_return`, `clippy::uninhabited_references` coverage for infallible destructuring match scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::let_and_return, clippy::uninhabited_references
- Functions: infallible_destructuring_match_enum, infallible_destructuring_match_struct, infallible_destructuring_match_struct_with_noncopy, never_enum, match_on, main
- Structs: TupleStruct, NonCopy, TupleStructWithNonCopy
- Enums: SingleVariantEnum, EmptyEnum
- Impl blocks: EmptyEnum
- Macros: match_enum, match_struct, match_never_enum
- API families used: numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.

## Dependencies
- Crate attributes: #![feature(exhaustive_patterns, never_type)]; #![allow(dead_code, unreachable_code, unused_variables)]; #![allow(clippy::let_and_return, clippy::uninhabited_references)]

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::let_and_return, clippy::uninhabited_references, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 135 lines, 2836 bytes.
- Lint levels are declared with crate attributes, including #![feature(exhaustive_patterns, never_type)]; #![allow(dead_code, unreachable_code, unused_variables)]; #![allow(clippy::let_and_return, clippy::uninhabited_references)].
- Inline comments mark expected behavior, including: This should lint!; This shouldn't (inside macro); This shouldn't!; Neither should this!; This should lint! (keeping `ref` in the suggestion); The lint shouldn't pick this up, as `let` won't work here!.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
