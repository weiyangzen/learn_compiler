# Research: sources/rust/compiler/rustc_driver_impl/src/session_diagnostics.rs

## Purpose

`session_diagnostics.rs` defines structured diagnostics used by the driver for rlink errors, MIR emission failures, ICE reporting, and unstable feature metrics failures.

## Important APIs/Data Structures

The file contains `#[derive(Diagnostic)]` structs such as `CantEmitMIR`, `RlinkUnableToRead`, `RLinkWrongFileType`, `RLinkEmptyVersionNumber`, `RLinkEncodingVersionMismatch`, `RLinkRustcVersionMismatch`, `RlinkNotAFile`, `RlinkCorruptFile`, `Ice`, `IceBugReport`, `UpdateNightlyNote`, `IceBugReportInternalFeature`, `IceVersion`, `IcePath`, `IcePathError`, `IceFlags`, `IceExcludeCargoDefaults`, and `UnstableFeatureUsage`. `IcePathErrorEnv` is a `Subdiagnostic`.

## Control Flow

There is no executable flow beyond macro-generated diagnostic conversion. Driver code constructs these structs with relevant fields and passes them to diagnostic context methods such as `emit_fatal`, `emit_err`, `emit_note`, or `emit_warn`.

## Dependencies

The module depends on `rustc_macros::{Diagnostic, Subdiagnostic}`, `std::error::Error`, IO/path types, and diagnostic macro support in the compiler.

## Integration Points

`rustc_driver_impl/src/lib.rs` imports these diagnostics for `process_rlink`, MIR emission, feature metrics, and ICE hook reporting. The diagnostic strings are inline rather than Fluent message keys.

## Risks

Field names must match interpolation placeholders in `#[diag]` and `#[note]` attributes. Because these are user-visible messages, wording changes affect UI tests. `UnstableFeatureUsage` stores a boxed dynamic error, so conversion to diagnostic args depends on `IntoDiagArg` support.

## Test/Build Signals

Build success validates derive macro expansion and interpolation fields. UI tests should cover rlink error modes, MIR emit failures, ICE notes, ICE file path errors, and feature-usage dump failures.
