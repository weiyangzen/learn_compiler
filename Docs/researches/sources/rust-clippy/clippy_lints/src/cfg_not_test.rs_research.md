# Research: sources/rust-clippy/clippy_lints/src/cfg_not_test.rs

## Purpose
This file defines the early lint `CFG_NOT_TEST`, which reports `cfg` expressions that exclude code from test builds, such as `#[cfg(not(test))]`.

## Important APIs and Data Structures
- `declare_clippy_lint!` declares `CFG_NOT_TEST` as a restriction lint.
- `CfgNotTest` is declared with `declare_lint_pass!`.
- `EarlyLintPass::check_attribute` inspects parsed attributes before type checking.
- `contains_not_test(cfg, not)` recursively walks `CfgEntry` trees and tracks whether the current expression is under a `not`.

## Control Flow
`check_attribute` only processes attributes named `cfg_trace`. It extracts `EarlyParsedAttribute::CfgTrace`, then calls `contains_not_test` starting with `not = false`. The recursive helper propagates through `all` and `any`, flips the flag for `not`, and returns true when it sees the `test` name-value while under negation. A diagnostic includes a help and note explaining the coverage concern.

## Dependencies
This file uses rustc AST parsed attribute structures (`CfgEntry`, `AttrItemKind`, `EarlyParsedAttribute`) and the early lint APIs (`EarlyContext`, `EarlyLintPass`). It uses `span_lint_and_then` from `clippy_utils` for richer diagnostic output.

## Integration Points
As an early lint pass, it runs before HIR/type-level lints and catches cfg attributes at the AST attribute level. The pass is registered by the lint infrastructure through the declared pass and lint info.

## Risks
The implementation only examines `cfg_trace` parsed attributes, so it relies on rustc providing that representation for relevant cfg syntax. The boolean tracking is intentionally simple and detects `not(test)` nested under `all` or `any`, but future cfg expression forms would need explicit handling.

## Test and Build Signals
Tests should include direct `not(test)`, nested `all` and `any` forms, non-negated `test`, unrelated cfg keys, and malformed or unexpected attribute shapes. Build signals are changes in rustc AST attribute parsing and `sym::cfg_trace`.
