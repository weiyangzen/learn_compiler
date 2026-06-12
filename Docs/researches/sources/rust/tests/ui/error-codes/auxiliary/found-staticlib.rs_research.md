# Research: sources/rust/tests/ui/error-codes/auxiliary/found-staticlib.rs

## Purpose
`sources/rust/tests/ui/error-codes/auxiliary/found-staticlib.rs` is a rustc UI-test source focused on specific rustc diagnostic error-code behavior and examples. The file is driven by compiletest directives and embedded source expectations; it has 4 lines and 68 bytes. The expected behavior is diagnostic-oriented even when no explicit pass directive is present in this source file.

## Important APIs/Data Structures
- Test directives: `no-prefer-dynamic`.
- Crate attributes: `#![crate_type = "staticlib"]`.
- Declared Rust items: `fn foo`.
- Item-kind counts: `fn`=1.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- The file relies only on the Rust test harness and standard prelude/core behavior visible in the source; no auxiliary files are consulted for this report.

## Integration Points
- Belongs to `tests/ui/error-codes`, so it integrates with rustc compiletest as a focused regression or behavior check for specific rustc diagnostic error-code behavior and examples.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Main risk is under-specifying the regression: simplifying the source can accidentally remove the exact compiler path the UI test protects.

## Test/Build Signals
- Compiletest directives found: `no-prefer-dynamic`.
- Embedded diagnostic annotations: `0`.
- Located under `auxiliary`, so it is intended to be built as support for another UI test rather than as an isolated primary test.
