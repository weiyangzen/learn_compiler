# Research: sources/rust/compiler/rustc_metadata/src/errors.rs

## Purpose

This file defines typed diagnostics for `rustc_metadata`: crate loading, metadata format rejection, linker dependency selection, native library collection, runtime injection, target modifier compatibility, and metadata file output.

## Important APIs/data structures

Most diagnostics derive `Diagnostic` or `Subdiagnostic` from `rustc_macros`, including `RlibRequired`, `CrateDepMultiple`, `TwoPanicRuntimes`, `MissingNativeLibrary`, `FullMetadataNotFound`, and target-modifier mismatch diagnostics.

Manual `Diagnostic` implementations exist for `MultipleCandidates`, `InvalidMetadataFiles`, and `CannotFindCrate`, because they need dynamic notes, help, or candidate lists. `MissingNativeLibrary::new` computes a suggested trimmed library name.

## Control flow

The file has little runtime flow. Diagnostic construction happens in callers, while derive attributes specify message text, spans, labels, notes, helps, and error codes. Manual implementations build `Diag` values, attach arguments, add candidate notes, and conditionally emit target/sysroot suggestions.

## Dependencies

It depends on `rustc_errors`, `rustc_macros`, `rustc_span`, `rustc_target::spec`, `std::path`, and `crate::locator::CrateFlavor`.

## Integration points

`creader`, `locator`, `dependency_format`, `native_libs`, and `fs` emit these diagnostics. Error codes such as E0463, E0464, E0460, E0461, E0462, E0514, E0519, and E0786 are part of rustc's user-facing diagnostic contract.

## Risks

Changing message text can require UI test updates and can affect tooling that consumes diagnostics. Manual diagnostics must keep arguments aligned with message placeholders. Suggestion logic in `CannotFindCrate` depends on target tier, release channel, and whether `core` is missing.

## Test/build signals

Rustc UI tests are the main signal because diagnostics are snapshot-tested. `cargo check -p rustc_metadata` and `cargo check -p rustc_errors`-compatible derives catch structural errors.
