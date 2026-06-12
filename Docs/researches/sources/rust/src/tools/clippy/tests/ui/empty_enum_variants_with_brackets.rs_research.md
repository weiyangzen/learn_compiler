# Research: sources/rust/src/tools/clippy/tests/ui/empty_enum_variants_with_brackets.rs

## Purpose
This Clippy UI test fixture targets enum variants with empty field brackets, no effect. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `even_odd`, `natural_number`, `redundant_parentheses_function_call`, `redundant_parentheses_function_call_2`, `issue16157`, `variant_with_braces`, `variant_with_comments_and_cfg`, `main`. enums: `PublicTestEnum`, `TestEnum`, `EvenOdd`, `NaturalOrNot`, `RedundantParenthesesFunctionCall`, `RedundantParenthesesFunctionCall2`, `TestEnumWithFeatures`, `Foo`, `PubFoo`, `E`, and 3 more. derives under test: `Clone`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `even_odd`, `natural_number`, `redundant_parentheses_function_call`, `redundant_parentheses_function_call_2`, `issue16157`, `variant_with_braces`, `variant_with_comments_and_cfg` isolate individual trigger shapes. Modules `issue12551` group related examples and keep similarly named items from colliding.

## Dependencies
`feature(more_qualified_paths)`. Lints explicitly involved include `empty_enum_variants_with_brackets`, `no_effect`.

## Integration Points
Lint configuration is declared through `warn(clippy::empty_enum_variants_with_brackets)`, `allow(clippy::no_effect)`. Expected diagnostics are embedded with compiletest `//~` annotations (11 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 11 expected diagnostic marker lines. Explicit compiletest severity markers appear 1 times.

## Source Notes
The fixture has 164 source lines and 3815 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
