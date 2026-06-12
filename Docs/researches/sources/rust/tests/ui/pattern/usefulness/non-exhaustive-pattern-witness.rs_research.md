# Research: sources/rust/tests/ui/pattern/usefulness/non-exhaustive-pattern-witness.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises non-exhaustive type or pattern handling, exhaustiveness checking, slice/array pattern coverage. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/non-exhaustive-pattern-witness.rs`.

## Important APIs/Data Structures
- Local declarations: `function struct_with_a_nested_enum_and_vector`, `function enum_with_single_missing_variant`, `function enum_with_multiple_missing_variants`, `function enum_with_excessive_missing_variants`, `function enum_struct_variant`, `function vectors_with_nested_enums`, `function missing_nil`, `function main`, `struct Foo`, `enum Color`, `enum Direction`, `enum ExcessiveEnum`, `enum Enum`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 7 match expressions, 4 range patterns/operators, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- No nonlocal project dependency is required beyond the Rust UI compiletest harness, the standard/core library items named in the file, and any crate attributes in the source.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 7 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/non-exhaustive-pattern-witness.rs` (or the corresponding UI-test shard in the Rust test harness).
