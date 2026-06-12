# Research: sources/rust/tests/ui/parser/tuple-index-suffix.rs

## Purpose
Primary source comment: Regression test for both the original regression in #59418 where invalid suffixes in indexing. In the broader `parser` UI-test area, this test exercises parser and lexer behavior for deliberately narrow syntax cases.
Additional source comments highlight: positions were accidentally accepted, and also for the removal of the temporary carve out that.; mitigated ecosystem impact following trying to reject #59418 (this was implemented as a FCW.; tracked in #60210).

## Important APIs/Data Structures
- Named Rust items in this source: struct `X`, fn `main`, fn `previous_carve_outs`, fn `numeral_struct_field_name_suffix_invalid`, fn `numeral_struct_field_name_suffix_previous_carve_out`, fn `offset_of_suffix`, struct `Struct`.
- Important tested constructs: macro expansion interaction.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- rustc parses the crate, applies UI-test directives, and either reaches later compiler phases or emits annotated parse/lex diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `X`, fn `main`, fn `previous_carve_outs`, fn `numeral_struct_field_name_suffix_invalid`, fn `numeral_struct_field_name_suffix_previous_carve_out`, fn `offset_of_suffix`.
- Focused constructs in the file include macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `repr(C)`.

## Integration Points
- Integrates with rustc lexer/parser recovery, AST lowering entry points for item/type/pattern/expression grammar, and UI stderr normalization.

## Risks
- Parser recovery, token splitting, delimiter matching, and diagnostic span changes can alter the expected UI output.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=22.
- Representative annotated diagnostics: ERROR `suffixes on a tuple index are invalid`; ERROR `suffixes on a tuple index are invalid`; ERROR `suffixes on a tuple index are invalid`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
