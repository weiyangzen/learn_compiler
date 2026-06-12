# Research: sources/rust/compiler/rustc_builtin_macros/src/errors.rs

## Purpose
This file is the diagnostic type catalog for `rustc_builtin_macros`. It defines structured errors, warnings, suggestions, notes, and labels used across macro expansion modules, deriving implementations, inline assembly parsing, test harness generation, EII expansion, formatting, environment macros, and source inclusion.

## Important APIs/data structures
Most items are `#[derive(Diagnostic)]` or `#[derive(Subdiagnostic)]` structs/enums. Notable groups include format diagnostics (`InvalidFormatString`, `FormatUnusedArg`, `FormatPositionalMismatch`, `FormatUnknownTrait`), env diagnostics (`EnvNotDefined`, `EnvNotDefinedWithUserMessage`, `EnvNotUnicode`), test diagnostics, allocator diagnostics, derive/default diagnostics, inline assembly diagnostics, and EII diagnostics. A few custom `Diagnostic` or `Subdiagnostic` impls build messages dynamically, such as `EnvNotDefinedWithUserMessage`, `AsmClobberNoReg`, and `FormatUnusedArg` as a subdiagnostic.

## Control flow
This file has little runtime control flow. Expanders instantiate these diagnostic structs with spans and context, then call `emit_err`, `create_err`, or convert into `Diag`. Derived diagnostics encode message templates, labels, suggestions, and applicability, while custom impls build `Diag` objects manually when derived messages are insufficient.

## Dependencies
The file depends on `rustc_errors` diagnostic traits and message formatting, `rustc_macros` derive macros, `rustc_span` spans/symbols/idents, and rustc error code constants. It is imported by many sibling modules as `crate::errors`.

## Integration points
This is the central diagnostics API for the crate. Changes affect user-facing compiler output and UI test baselines. It supplies types consumed by `env.rs`, `format.rs`, `eii.rs`, `global_allocator.rs`, `test.rs`, `test_harness.rs`, `proc_macro_harness.rs`, `source_util.rs`, `trace_macros.rs`, and other built-in macro modules outside this work item.

## Risks
Diagnostic text, labels, and suggestion applicability are externally visible through rustc UI tests. Incorrect primary spans or machine-applicable suggestions can produce bad fixes in IDEs and `rustfix`. Because the file aggregates unrelated diagnostics, broad edits can accidentally affect multiple macro families.

## Test/build signals
Compilation verifies derive macro usage, field names used in templates, and trait impl correctness. The stronger signal is rustc UI tests, which compare emitted diagnostics and suggestions. Any changed wording or span labeling generally requires deliberate UI test updates.
