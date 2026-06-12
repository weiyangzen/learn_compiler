# Research: sources/rust/tests/ui/thread-local/thread-local-static.rs

## Purpose
This source is a negative diagnostic coverage case for thread-local storage, centered on `thread-local-static` and the thread-local attribute, TLS initialization, and destructor behavior. It enables `thread_local`.

## Important APIs/Data Structures
- declared items include `static mut`, `fn g`, `fn main`.
- unstable features: `thread_local`.
- notable attributes: `#[thread_local]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic TLS declarations or `thread_local!` accessors exercise initialization, access, or drop order const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `edition:2018`.
- feature gates: `thread_local`.

## Integration Points
- This report should be read as a leaf UI test tied to the thread-local attribute, TLS initialization, and destructor behavior. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- TLS support varies across targets, so initialization/destructor changes can expose target-specific failures.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `edition:2018`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: thread-local statics cannot be accessed`; `ERROR: use of mutable static is unsafe`.
- Source size: 14 line(s); this report was generated from the listed source file only.
