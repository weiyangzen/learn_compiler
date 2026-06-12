# Research: sources/rust/compiler/rustc_error_codes/src/lib.rs

## Purpose

`lib.rs` centralizes the active rustc error-code list in a higher-order macro and documents the policy for removed or no-longer-emitted codes.

## Important APIs/Data Structures

The exported `error_codes!($macro:path)` macro invokes the supplied macro with a long numeric list of error codes. The crate denies invalid rustdoc codeblock attributes. Comments document removed codes and tie explanation files to RFC 1567.

## Control Flow

Macro expansion passes all listed codes to a caller-provided macro. There is no runtime behavior. Tidy tooling reads this macro syntax and compares it with markdown explanation files.

## Dependencies

The source has no external dependencies. It relies on macro export and rustdoc lint support.

## Integration Points

`rustc_errors` uses this macro to generate lookup support for `--explain` and diagnostic code handling. Tidy's `check_error_codes_docs` depends on the macro shape and the `error_codes/EXXXX.md` documentation convention.

## Risks

The comments warn not to remove emitted or historical codes directly; instead explanations should mark no-longer-emitted codes. Changing macro syntax can break tidy. Reordering or accidental omission can affect error explanation lookup and documentation checks.

## Test/Build Signals

Build success validates macro syntax. Tidy must pass for code documentation, and `rustc --explain EXXXX` paths should continue to resolve for listed codes with explanations.
