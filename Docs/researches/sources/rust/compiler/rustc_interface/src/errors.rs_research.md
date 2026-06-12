# Research: sources/rust/compiler/rustc_interface/src/errors.rs

## Purpose
This file defines diagnostic structs for errors and warnings emitted by `rustc_interface`. The diagnostics cover crate naming, identifier restrictions, output path conflicts, proc macro crate settings, output option conflicts, target feature requirements, and unsupported crate types.

## Important APIs/Data Structures
Each type derives `Diagnostic` and uses `#[diag]`, `#[note]`, `#[primary_span]`, and `#[suggestion]` attributes. Important structs include `CrateNameDoesNotMatch`, `CrateNameInvalid`, `FerrisIdentifier`, `EmojiIdentifier`, `MixedBinCrate`, `MixedProcMacroCrate`, output file errors, `ProcMacroCratePanicAbort`, multiple-output diagnostics, `AbiRequiredTargetFeature`, and unsupported crate type diagnostics.

## Control Flow
The file contains no runtime logic beyond data carried into generated diagnostic implementations. Callers construct these structs and emit them through diagnostic contexts; the derive macro turns fields and attributes into diagnostic messages.

## Dependencies
The file depends on `std::io`, `Path`, `CrateType`, `rustc_macros::Diagnostic`, spans and symbols, and target triples.

## Integration Points
Compiler interface setup, session/config validation, output path validation, and codegen target checks instantiate these diagnostics. Localization and diagnostic rendering consume the derive metadata.

## Risks
Diagnostic field names must match format placeholders. Suggestions need accurate applicability and spans. Because these diagnostics are user-facing, wording changes may affect UI tests.

## Test/Build Signals
Signals include compile-time diagnostic derive validation and UI tests that assert emitted messages for invalid crate names, emoji identifiers, output conflicts, and unsupported crate types.
