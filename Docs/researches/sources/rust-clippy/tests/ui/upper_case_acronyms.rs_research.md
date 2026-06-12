# Research: sources/rust-clippy/tests/ui/upper_case_acronyms.rs

## Purpose

This UI test covers `clippy::upper_case_acronyms` for type and variant names, public-item exceptions, configured acronym behavior, and acronym splitting edge cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::upper_case_acronyms`. Functions: `main`. Structs: `HTTPResponse`, `CString`, `GCCLLVMSomething`, `NOWARNINGHERE`, `ALSONoWarningHERE`, `JSON`. Enums: `Flags`, `ParseError`, `ParseErrorPrivate`, `YAML`, `AllowOnField`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 12 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/upper_case_acronyms.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 12 expected diagnostic annotations. Most common expected diagnostics: `upper_case_acronyms` (12). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
