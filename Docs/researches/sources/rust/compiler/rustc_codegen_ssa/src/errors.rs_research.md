# Research: sources/rust/compiler/rustc_codegen_ssa/src/errors.rs

## Purpose

`errors.rs` centralizes diagnostics emitted by `rustc_codegen_ssa` and adjacent backend/linking code. Most items are `Diagnostic` or `Subdiagnostic` structs/enums used by codegen, archive handling, linker setup, target-feature validation, LTO checks, intrinsic validation, and debug-info processing.

## Important APIs and Data Structures

- CGU reuse diagnostics: `IncorrectCguReuseType`, `CguNotRecorded`, `MissingQueryDepGraph`, `MalformedCguName`, and `NoModuleNamed`.
- File/linker/archive diagnostics: `LibDefWriteFailure`, `VersionScriptWriteFailure`, `SymbolFileWriteFailure`, `CopyPathBuf`, `CopyPath`, `CreateTempDir`, `AddNativeLibrary`, `ArchiveBuildFailure`, and `IncompatibleArchiveFormat`.
- Linker diagnostics: `LinkingFailed`, `LinkerNotFound`, `UnableToExeLinker`, MSVC-specific helper diagnostics, self-contained linker errors, and static library native artifact notes.
- `ThorinErrorWrapper` translates split DWARF packaging errors from `thorin`.
- `LinkRlibError` and `ExtractBundledLibsError` describe rlib and bundled native library failures.
- `InvalidMonomorphization` contains many E0511 variants for bad intrinsic and SIMD monomorphizations.
- Target-feature diagnostics include `TargetFeatureSafeTrait`, `ForbiddenTargetFeatureAttr`, `TargetFeatureDisableOrEnable`, `FeatureNotValid`, and `ForbiddenCTargetFeature`.
- LTO diagnostics include `LtoDisallowed`, `LtoDylib`, `LtoProcMacro`, and `DynamicLinkingWithLTO`.

## Control Flow

Most types are declarative and become diagnostics through derive macros. Custom control flow appears in `ThorinErrorWrapper::into_diag`, which maps external `thorin::Error` variants to rustc messages, and `LinkingFailed::into_diag`, which builds a concise linker failure diagnostic. `LinkingFailed` optionally prints the full command in verbose mode; otherwise it clears the environment, groups omitted object files and rlibs, masks sysroot paths, emits escaped linker output, and adds native-library hints when undefined references appear.

`TargetFeatureDisableOrEnable::into_diag` manually builds a diagnostic so it can optionally attach a span and missing-features subdiagnostic. `ExpectedPointerMutability` implements `IntoDiagArg` to render pointer mutability fragments used by intrinsic diagnostics. `DebugArgPath` renders paths with `Debug` formatting for diagnostics where display formatting would lose precision.

## Dependencies

This file depends on `rustc_errors`, `rustc_macros`, `rustc_span`, `rustc_middle` types and layout errors, `rustc_abi::NumScalableVectors`, crate-local `Command`, and `CguReuse`. It also references external crates such as `thorin`, `regex`, and `bstr` in diagnostic formatting paths.

## Integration Points

All major codegen subsystems refer to these diagnostics: `base.rs` emits CPU and duplicate-main errors, backend/link modules emit linker/archive/native-library errors, MIR intrinsic lowering emits `InvalidMonomorphization`, target-feature parsing emits feature diagnostics, and debug packaging emits `ThorinErrorWrapper` diagnostics.

## Risks

Because diagnostics are part of compiler UX and UI-test output, message wording and labels are compatibility-sensitive. `ThorinErrorWrapper` has an `unimplemented!` fallback for untranslated external errors, so new `thorin` variants can become compiler panics until mapped. `LinkingFailed` performs byte-level `OsString` manipulation and grouping; mistakes can hide crucial linker arguments or produce invalid command notes.

## Test and Build Signals

Signals include UI tests for diagnostic messages, linker failure tests across GNU/MSVC/apple-style toolchains, intrinsic monomorphization tests for E0511 variants, target-feature validation tests, LTO mode tests, and split-debuginfo packaging tests. Snapshot-style UI tests are the primary guard for accidental message drift.
