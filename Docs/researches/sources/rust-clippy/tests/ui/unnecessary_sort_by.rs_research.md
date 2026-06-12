# Research: sources/rust-clippy/tests/ui/unnecessary_sort_by.rs

## Purpose

This UI test exercises `clippy::unnecessary_sort_by` where comparator closures can become `sort`, `sort_by_key`, `sort_by_cached_key`, or `Reverse`-based forms.

## Important APIs/Data Structures

Primary lint surface: `clippy::stable_sort_primitive`, `clippy::useless_vec`. Functions: `unnecessary_sort_by`, `id`, `name`, `wrapped`, `test`, `name`, `test`, `main`, and 2 more. Structs: `Test`, `Wrapper`, `Test`, `Item`, `Foo`, `Baz`. Modules: `issue_5754`, `issue_6001`. Imports and extern crates include `std::cell::Ref`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue_5754`, `issue_6001` isolate issue regressions and non-lint cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 22 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::cell::Ref`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_sort_by.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 22 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_sort_by` (22). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
