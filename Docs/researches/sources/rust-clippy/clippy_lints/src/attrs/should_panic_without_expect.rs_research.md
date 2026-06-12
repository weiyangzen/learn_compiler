# Research: sources/rust-clippy/clippy_lints/src/attrs/should_panic_without_expect.rs

## Purpose

`should_panic_without_expect.rs` implements `SHOULD_PANIC_WITHOUT_EXPECT`, encouraging tests to include an expected panic message.

## Important APIs/Data Structures

The module entry is `check(cx, attr)`. It inspects `AttrKind::Normal`, `AttrItemKind::Unparsed`, `AttrArgs::Eq`, `AttrArgs::Delimited`, and raw token trees for `expected = "..."`.

## Control Flow

`check` returns early for `#[should_panic = "..."]`. It then recognizes the delimited form whose first tokens are `expected`, `=`, and a literal. Any other normal `should_panic` attribute receives a placeholder suggestion for `#[should_panic(expected = /* panic message */)]`.

## Dependencies

Dependencies include the parent `Attribute` alias and lint constant, Clippy suggestion diagnostics, rustc AST token and attribute types, `Applicability`, `EarlyContext`, and `sym`.

## Integration Points

This check is invoked by `PostExpansionEarlyAttributes::check_attribute` when the attribute name is `should_panic`. It integrates with test-only code when Clippy is run on test targets.

## Risks

The token-level parser is deliberately narrow; unusual but valid future attribute syntax could be missed. The suggestion contains placeholders, so it is not machine applicable.

## Test/Build Signals

Build signals are successful compilation against rustc AST token APIs. Test signals should include bare `#[should_panic]`, equal-string form, `expected =` form, malformed attributes, and test-target Clippy runs.
