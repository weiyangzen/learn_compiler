# Research: sources/rust/tests/ui/thread-local/no-unstable.rs

## Purpose
This source is a negative diagnostic coverage case for thread-local storage, centered on `no-unstable` and the thread-local attribute, TLS initialization, and destructor behavior.

## Important APIs/Data Structures
- declared items include `static FOO`, `static BAR`, `static BAZ`, `fn main`.
- notable attributes: `#[used(linker)]`, `#[used]`, `#[cfg_attr(true, rustc_dummy = 17)]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic TLS declarations or `thread_local!` accessors exercise initialization, access, or drop order expected-error annotations pin 4 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to the thread-local attribute, TLS initialization, and destructor behavior. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- TLS support varies across targets, so initialization/destructor changes can expose target-specific failures.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=4.
- diagnostic examples: `ERROR: : use of an internal attribute [E0658]`; `ERROR: : use of an internal attribute [E0658]`; `ERROR: : `#[used(linker)]` is currently unstable [E0658]`; `ERROR: : `#[used]` attribute cannot be used on constants`.
- Source size: 17 line(s); this report was generated from the listed source file only.
