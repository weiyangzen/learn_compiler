# Research: sources/rust/src/tools/clippy/tests/ui/wildcard_enum_match_arm.rs

## Purpose
Tests `clippy::wildcard_enum_match_arm`, encouraging explicit enum variants instead of `_` arms when matching enums. The source currently has 136 lines and 3187 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important test surface: local enums, non-exhaustive auxiliary enum, diverging arms, unreachable code, or-pattern interactions, and issue regressions. Named items include function `is_monochrome`, function `main`, function `issue15091`, enum `Color`, enum `not`, enum `Enum`, enum `Foo`. Active Clippy lint markers found: `clippy::diverging_sub_expression`, `clippy::manual_non_exhaustive`, `clippy::single_match`, `clippy::uninlined_format_args`, `clippy::unnested_or_patterns`, `clippy::wildcard_enum_match_arm`, `clippy::wildcard_in_or_patterns`.

## Control Flow
Compiletest compiles the fixture with the crate-level lint attributes/directives, Clippy walks the example expressions, and comments such as `~` annotations mark the lines where diagnostics should appear. The `main` function and helper modules intentionally mix lint-positive and lint-negative examples so regressions show up as changed UI output.

## Dependencies
auxiliary test crate/proc-macro support named by compiletest directives.

## Integration Points
Lives under `src/tools/clippy/tests/ui`, so it is consumed by Clippy compiletest UI suites and compared with generated `.stderr`/`.fixed` expectations maintained beside the test tree.

## Risks
The fixture is sensitive to type inference, macro span classification, MSRV/edition gates, and diagnostic wording. A change in Rust formatting, iterator, pointer, or process APIs can make previously fixable suggestions invalid or alter expected spans.

## Test/Build Signals
validated by Clippy UI testing against expected diagnostics and stderr snapshots. Relevant directives/attributes include: //@aux-build:non-exhaustive-enum.rs; #![deny(clippy::wildcard_enum_match_arm)]; #![allow(dead_code, unreachable_code, unused_variables)]; #![allow(; clippy::diverging_sub_expression,; clippy::single_match,; clippy::uninlined_format_args,; clippy::unnested_or_patterns,.
