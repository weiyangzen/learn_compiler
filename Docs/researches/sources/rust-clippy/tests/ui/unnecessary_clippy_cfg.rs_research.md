# Research: sources/rust-clippy/tests/ui/unnecessary_clippy_cfg.rs

## Purpose

This UI test covers `clippy::unnecessary_clippy_cfg` for crate-level and item-level `cfg_attr(clippy, ... clippy::lint ...)` forms, including mixed rustc and Clippy lint lists.

## Important APIs/Data Structures

Primary lint surface: `clippy::duplicated_attributes`, `clippy::unnecessary_clippy_cfg`, `clippy::non_minimal_cfg`. Functions: `main`. Structs: `Bar`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 8 `//~` annotations.

## Dependencies

UI directives/features: `no-rustfix`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_clippy_cfg.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable.

## Test/Build Signals

Important signals: rustfix disabled; 8 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_clippy_cfg` (8). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
