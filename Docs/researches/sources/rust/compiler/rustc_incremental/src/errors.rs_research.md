# Research: sources/rust/compiler/rustc_incremental/src/errors.rs

## Purpose

`errors.rs` centralizes structured diagnostics for `rustc_incremental`. It defines `#[derive(Diagnostic)]` structs used by dependency graph assertion checks, clean/dirty incremental test attributes, cache file format handling, session directory filesystem management, and incremental state assertions.

The file contains data-only diagnostic definitions; behavior lives in the modules that construct and emit these diagnostics.

## Important APIs/data structures

Each public item in this file is a `pub(crate)` diagnostic struct. Important groups include:

- Dep graph assertion diagnostics: `UnrecognizedDepNode`, `MissingIfThisChanged`, `Ok`, and `NoPath`.
- Clean/dirty attribute diagnostics: `AssertionAuto`, `UndefinedCleanDirtyItem`, `UndefinedCleanDirty`, `RepeatedDepNodeLabel`, `UnrecognizedDepNodeLabel`, `NotDirty`, `NotClean`, `NotLoaded`, and `UncheckedClean`.
- File write diagnostics: `DeleteOld`, `CreateNew`, and `WriteNew`.
- Filesystem/session diagnostics: `CanonicalizePath`, `CreateIncrCompDir`, `CreateLock`, `DeleteLock`, `HardLinkFailed`, `DeletePartial`, `DeleteFull`, `Finalize`, `InvalidGcFailed`, `FinalizedGcFailed`, `SessionGcFailed`, `DeleteIncompatible`, `LoadDepGraph`, and `MoveDepGraph`.
- Incremental state diagnostics: `AssertNotLoaded` and `AssertLoaded`.
- Corruption/loading diagnostics near the rest of the file are used by persistence modules to report corrupt cache artifacts and setup failures.

Fields are typed as `Span`, `Symbol`, `String`, `Path`, `PathBuf`, and `std::io::Error`, matching the information needed by diagnostic messages and notes.

## Control flow

There is no runtime control flow beyond construction by callers and macro-derived diagnostic emission. The `#[diag]`, `#[primary_span]`, `#[note]`, and `#[help]` attributes define how rustc's diagnostic machinery formats each struct.

`CreateLock` includes conditional help/note fields such as `is_unsupported_lock` and `is_cargo`, allowing the diagnostic derive machinery to decide which additional messages apply.

## Dependencies

This module depends on `rustc_macros::Diagnostic` for derive expansion and `rustc_span::{Span, Symbol}` for spanful and symbolic diagnostic arguments. Standard `Path`, `PathBuf`, and `io::Error` are used for filesystem diagnostics.

## Integration points

All other files in this subset import `crate::errors` and emit these diagnostics through `tcx.dcx()` or `sess.dcx()`. `assert_dep_graph.rs` uses the dep graph assertion diagnostics. `persist::clean` uses clean/dirty diagnostics. `persist::file_format`, `persist::fs`, and `persist::load` use cache persistence and filesystem diagnostics.

Because diagnostics are macro-driven, the text in this file is part of rustc's user- and test-visible output.

## Risks

Changing message text can break UI tests. Changing field names can break `#[diag]` interpolation and all call sites. Changing diagnostic severity is not done here directly, but callers choose between warning, error, fatal, note, and delayed bug; the structs must remain compatible with those usage contexts.

Path-related diagnostics use borrowed paths in some structs and owned `PathBuf` in others. Incorrect lifetimes or ownership changes can make call sites harder to satisfy.

## Test/build signals

Build success validates diagnostic macro expansion and field interpolation. UI tests around incremental compilation and dep graph assertions validate exact messages. Filesystem-related behavior is indirectly tested by incremental compilation tests and by session-directory unit tests in `persist/fs/tests.rs`.
