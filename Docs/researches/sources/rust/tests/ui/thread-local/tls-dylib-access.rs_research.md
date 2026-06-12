# Research: sources/rust/tests/ui/thread-local/tls-dylib-access.rs

## Purpose
This source is a runtime pass coverage case for thread-local storage, centered on `tls-dylib-access` and the thread-local attribute, TLS initialization, and destructor behavior. It enables `cfg_target_thread_local`.

## Important APIs/Data Structures
- declared items include `fn main`.
- unstable features: `cfg_target_thread_local`.
- notable attributes: `#[cfg(target_thread_local)]`.
- imports/crates: `extern crate tls_export;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases.

## Dependencies
- harness directives: `aux-build: tls-rlib.rs`; `aux-build: tls-export.rs`.
- source imports/crates: `extern crate tls_export;`.
- feature gates: `cfg_target_thread_local`.

## Integration Points
- This report should be read as a leaf UI test tied to the thread-local attribute, TLS initialization, and destructor behavior. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `aux-build: tls-rlib.rs`; `aux-build: tls-export.rs`; `run-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 19 line(s); this report was generated from the listed source file only.
