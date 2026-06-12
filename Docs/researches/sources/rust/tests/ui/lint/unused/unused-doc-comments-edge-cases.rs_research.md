# Research: sources/rust/tests/ui/lint/unused/unused-doc-comments-edge-cases.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused doc comments edge cases`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `doc_comment_on_match_arms`, `doc_comment_between_if_else`, `doc_comment_on_expr`, `doc_comment_on_expr_field`, `doc_comment_on_pat_field`, `doc_comment_on_generic`, `doc_comment_on_block`, `foo`, `main`; structs `S`; lint attributes `deny(unused_doc_comments)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `match` expressions, `if`/`else` branches.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=10.

## Source-Derived Notes
- Notable comments: / useless doc comment | / useless doc comment | / useless doc comment.
- Lint/topic tokens seen in source: `expect`, `unused`, `unused_doc_comments`, `ed`.
