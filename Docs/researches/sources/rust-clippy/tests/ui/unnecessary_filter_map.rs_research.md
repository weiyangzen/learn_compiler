# Research: sources/rust-clippy/tests/ui/unnecessary_filter_map.rs

## Purpose

This UI test targets `clippy::unnecessary_filter_map`, showing closures that can become `filter`, `map`, or direct adapters and edge cases where `None` changes item type.

## Important APIs/Data Structures

Primary lint surface: `clippy::redundant_closure`. Functions: `main`, `filter_map_none_changes_item_type`, `severity`, `foo`, `send_response`, `on_error_warn`, `foo`, `foo`, and 3 more. Structs: `ServerError`, `S`, `PendingRequest`, `Node`, `S`, `Signature`, `S`. Enums: `Severity`, `Value`. Modules: `comment_483920107`, `comment_611006622`, `comment_621925270`, `comment_1052978898`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `comment_483920107`, `comment_611006622`, `comment_621925270`, `comment_1052978898` isolate issue regressions and non-lint cases; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 6 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_filter_map.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 6 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_filter_map` (6). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
