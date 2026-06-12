# Research: sources/rust/tests/ui/static/static-align.rs

## Purpose
This UI test captures static item semantics, thread-local static handling, extern item linkage for `static-align`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 consts, 3 functions, 1 impl, 10 statics, 1 struct. Key names: `static A`, `static B`, `static EXPORTED`, `static C`, `struct HasDrop`, `const HasDrop`, `impl Drop for HasDrop`, `function drop`, `static LOCAL`, `static CONST_LOCAL`, `static HASDROP_LOCAL`, `static HASDROP_CONST_LOCAL`, `static more_attr_testing`, `function thread_local_ptr`, and 3 more. Important attributes/features: `feature(static_align)`, `deny(non_upper_case_globals)`, `rustc_align_static(64)`, `rustc_align_static(4096)`, `rustc_align_static(128)`, `rustc_align_static(128)`, `rustc_align_static(4096)`, `allow(unused_mut, reason = "test attribute handling")`, `cfg_attr(true, rustc_align_static(4096))`, `cfg_attr(any(true), cfg_attr(true, rustc_align_static(4096)))`, `allow(unused_mut, reason = "test attribute handling")`, `allow(unused_mut, reason = "test attribute handling")`; 4 additional entries omitted from this summary. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `drop`, `thread_local_ptr`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::cell::Cell`. Crate-level or lint attributes affect compilation: `feature(static_align)`, `deny(non_upper_case_globals)`, `allow(unused_mut, reason = "test attribute handling")`, `allow(unused_mut, reason = "test attribute handling")`, `allow(unused_mut, reason = "test attribute handling")`, `allow(unused_mut, reason = "test attribute handling")`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful compilation and execution under compiletest.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
