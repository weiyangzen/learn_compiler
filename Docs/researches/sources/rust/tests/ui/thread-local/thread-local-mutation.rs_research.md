# Research: sources/rust/tests/ui/thread-local/thread-local-mutation.rs

## Purpose
This source is a negative diagnostic coverage case for thread-local storage, centered on `thread-local-mutation` and the thread-local attribute, TLS initialization, and destructor behavior. It enables `thread_local`.

## Important APIs/Data Structures
- declared items include `static S`, `fn set_s`, `fn main`.
- unstable features: `thread_local`.
- notable attributes: `#[thread_local]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic TLS declarations or `thread_local!` accessors exercise initialization, access, or drop order expected-error annotations pin 1 compiler error site(s).

## Dependencies
- feature gates: `thread_local`.

## Integration Points
- This report should be read as a leaf UI test tied to the thread-local attribute, TLS initialization, and destructor behavior. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- TLS support varies across targets, so initialization/destructor changes can expose target-specific failures.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: cannot assign to immutable`.
- Source size: 18 line(s); this report was generated from the listed source file only.
