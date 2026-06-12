# Research: sources/rust/tests/ui/ufcs/ufcs-partially-resolved.rs

## Purpose

`sources/rust/tests/ui/ufcs/ufcs-partially-resolved.rs` is a rustc UI test focused on UFCS path resolution and explicit receiver handling. It provides negative diagnostic coverage for the source pattern named by `ufcs-partially-resolved.rs`.

## Important APIs/Data Structures

Important declared items are `trait Tr`, `type Y`, `fn Y`, `impl Tr for u8 {}`, `trait Dr`, `type X`, `fn Z`, `impl Dr for u8 {}`, `enum E`, `type A`, plus 1 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `trait Tr`, `type Y`, `fn Y`, `impl Tr for u8 {}`, `trait Dr`, `type X`, plus 5 more. Inline `//~` annotations expect 32 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Nightly feature gates appear in crate attributes: `associated_type_defaults`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/ufcs/ufcs-partially-resolved.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for UFCS path resolution and explicit receiver handling.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=32. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/ufcs/ufcs-partially-resolved.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
