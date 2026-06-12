# Research: sources/rust/tests/ui/thread-local/auxiliary/tls-export.rs

## Purpose
This source is a UI harness coverage case for thread-local storage, centered on `tls-export` and the thread-local attribute, TLS initialization, and destructor behavior. It enables `thread_local, cfg_target_thread_local`.

## Important APIs/Data Structures
- declared items include `static FOO`, `fn foo_addr`.
- unstable features: `thread_local`, `cfg_target_thread_local`.
- notable attributes: `#[cfg(target_thread_local)]`, `#[thread_local]`, `#[inline(never)]`.
- imports/crates: `extern crate tls_rlib;`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point TLS declarations or `thread_local!` accessors exercise initialization, access, or drop order const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases.

## Dependencies
- source imports/crates: `extern crate tls_rlib;`.
- feature gates: `thread_local`, `cfg_target_thread_local`.

## Integration Points
- This report should be read as a leaf UI test tied to the thread-local attribute, TLS initialization, and destructor behavior. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- TLS support varies across targets, so initialization/destructor changes can expose target-specific failures.
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 17 line(s); this report was generated from the listed source file only.
