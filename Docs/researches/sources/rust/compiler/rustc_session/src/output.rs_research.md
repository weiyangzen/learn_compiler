# Research: sources/rust/compiler/rustc_session/src/output.rs

## Purpose
This file centralizes output filename selection and crate-name/output validity checks for compilation artifacts. It maps crate types and target naming conventions to concrete `OutFileName`s and prevents obvious invalid output choices.

## Important APIs/Data Structures
`out_filename` chooses the executable or single output override when available, otherwise falls back to `filename_for_input`. `filename_for_input` builds default names for `Rlib`, dynamic libraries, static libraries, and executables using `Session` target suffix/prefix data and `-C extra-filename`. `filename_for_metadata` resolves metadata output. `validate_crate_name` checks the crate-name grammar used here. `invalid_output_for_target` validates crate-type support against target capabilities.

## Control Flow
For normal artifact naming, callers pass session, crate type, output map, and crate name. The selected path is checked by `check_file_is_writeable` when it is a real filesystem path. Crate-name validation accumulates diagnostics for empty names and invalid characters, then raises fatal if any occurred. Target support checks branch on crate type and target booleans such as `dynamic_linking`, `crt_static_allows_dylibs`, `only_cdylib`, and `executables`.

## Dependencies
This file depends on `Session`, `config::{CrateType, OutFileName, OutputFilenames, OutputType}`, target naming fields exposed through `Session`, and diagnostic types from `crate::errors`.

## Integration Points
Compiler driver and output setup code use this module when deciding where to write linked artifacts and metadata. It integrates with parsed `OutputFilenames`, target specification fields, and the diagnostics context owned by `Session`.

## Risks
Executable naming preserves explicit output paths and only adjusts extension when the target has an executable suffix. Static library naming delegates to `Session::staticlib_components`, so verbatim/staticlib behavior elsewhere must remain consistent. `is_writeable` treats missing files as writable, which is intentional but means parent-directory writability is not checked here.

## Test/Build Signals
No direct tests are present. Signals come from compile/link UI tests, target-specific output naming tests, crate-name diagnostics, and platform tests for read-only output behavior.
