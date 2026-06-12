# Research: sources/rust/src/tools/rustfmt/tests/source/fn-single-line/version_one.rs

## Purpose
Function-signature and body-formatting fixture for rustfmt, covering parameter layout, custom formatting, and single-line decisions.

## Important APIs/Data Structures
Declared Rust items: `fn foo_expr`, `fn foo_stmt`, `fn foo_decl_local`, `fn foo_decl_item`, `fn empty`, `fn foo_return`, `fn foo_where`, `fn fooblock`, `fn fooblock2`, `fn comment`, `fn comment2`, `fn only_comment`, `fn aaaaaaaaaaaaaaaaa_looooooooooooooooooooooong_name`, `fn lots_of_space`, `fn mac`, `trait CoolTypes`, plus 3 more. Rustfmt option markers: `fn_single_line: true`, `style_edition: 2015`. Fixture metrics: 80 lines, 6 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `foo_expr`, `foo_stmt`, `foo_decl_local`, `foo_decl_item`, `empty`, `foo_return`, `foo_where`, `fooblock`, plus 9 more; match expressions provide branch-formatting coverage.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `fn-single-line/version_one.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `fn_single_line: true`, `style_edition: 2015`.
