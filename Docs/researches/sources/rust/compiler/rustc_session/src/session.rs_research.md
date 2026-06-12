# Research: sources/rust/compiler/rustc_session/src/session.rs

## Purpose
This file defines the compiler `Session`, its construction, diagnostic emitter setup, session-level option accessors, target-derived behavior, incremental-compilation session state, and early diagnostics context. It is the central per-crate state container for `rustc_session`.

## Important APIs/Data Structures
`Session` contains the active target/host specs, parsed `Options`, target sysroot search path, `ParseSess`, feature state, cfg/check-cfg maps, compiler I/O, incremental-compilation state, self profiler, timing handler, code stats, lint store, CTFE backtrace policy, target features, dep-info tracking, target/host `FileSearch`, codegen backend capability flags, and used feature tracking.

Supporting types include `CtfeBacktrace`, `Limits`, `CompilerIO`, `DynLintStore`, `CodegenUnits`, `LintGroup`, `IncrCompSession`, and `EarlyDiagCtxt`. `build_session` is the main constructor. `default_emitter` and `mk_emitter` build diagnostic emitters for full and early contexts.

## Control Flow
`build_session` computes whether warnings can be emitted after lint caps, retrieves the global source map, creates the configured diagnostic emitter, initializes `DiagCtxt`, loads the host target, starts self-profiling if requested, creates `ParseSess`, builds host and target sysroot `SearchPath`s, constructs target and host `FileSearch`, initializes CTFE backtrace mode from `RUSTC_CTFE_BACKTRACE`, fills the `Session` struct, then calls `validate_commandline_args_with_session_available`.

Session methods provide effective views over options and target defaults. Examples include LTO selection, panic strategy, CRT-static policy, sanitizer flags, coverage levels, split debuginfo, DWARF version, stack protector support, unwind table requirements, codegen units, PLT policy, lifetime marker emission, default visibility, diagnostic width, and Apple deployment target parsing.

Incremental state transitions are explicit: `NotInitialized` becomes `Active` with a lock, then `Finalized` or `InvalidBecauseOfErrors`. Accessors panic if the state is invalid for the requested operation.

Validation checks combinations that need a full `Session`: PGO file existence, unwind table constraints, sanitizer support and mutual exclusion, CRT-static sanitizer conflicts, CFI/KCFI requirements, split LTO/VFE requirements, stack protector and small-data target support, branch protection architecture, DWARF version bounds, split debuginfo stability, XRay target support, linker flavor compatibility, function-return/indirect-branch architecture restrictions, x86 regparm constraints, and packed-stack support.

## Dependencies
The file depends on `rustc_errors`, `rustc_span`, `rustc_target`, `rustc_feature`, `rustc_hir::limit`, `rustc_data_structures`, `rustc_macros`, session `config`, `ParseSess`, `FileSearch`, `SearchPath`, lint definitions, and local diagnostics in `crate::errors`.

## Integration Points
Nearly every compiler phase receives or can access `Session` for diagnostics, source-map access, option-derived behavior, target properties, file search, profiling, lints, feature usage, and dep-info recording. Driver code calls `build_session`; parsing uses the embedded `ParseSess`; codegen and linking use the codegen/linker accessors; incremental compilation uses the state machine methods.

## Risks
This file encodes many policy decisions where option, target, and backend behavior meet. Changing accessors can affect codegen output, cache hashing assumptions, or diagnostics across the compiler. Validation emits diagnostics but does not always abort immediately, so callers rely on normal error handling later. `build_session` uses both parsed target and independently loaded host target; sysroot/path mistakes can break proc macros or host tools. Incremental state methods intentionally panic on illegal transitions.

## Test/Build Signals
Signals include full compiler build success, command-line UI tests, target-specific tests, sanitizer/LTO diagnostics, incremental compilation tests, diagnostics emitter tests, self-profile smoke tests, and platform tests for Apple deployment target or target feature behavior. There are no local unit tests in this file.
