# Research: sources/rust/tests/ui/layout/zero-sized-array-union.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: Various tests around the behavior of zero-sized arrays and unions. This matches the behavior of modern C compilers, though older compilers (and sometimes clang) treat `T[0]` as a "flexible It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `Empty`, struct `Empty2`, struct `Empty3`, struct `Empty4`, union `U1`, union `U2`, union `U3`, union `U4`, struct `Baz1`, type `TestBaz1`, struct `Baz2`, type `TestBaz2`, struct `Baz3`, type `TestBaz3`, plus 3 more. Representation attributes present: `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`. Relevant crate/item attributes include `feature(rustc_attrs)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`.

Key declared items:
- `struct Empty`
- `struct Empty2`
- `struct Empty3`
- `struct Empty4`
- `union U1`
- `union U2`
- `union U3`
- `union U4`
- `struct Baz1`
- `type TestBaz1`
- `struct Baz2`
- `type TestBaz2`
- ... plus 5 more.

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 4 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature rustc_attrs`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 4 total; samples: `~^ ERROR homogeneous_aggregate: Ok(Homogeneous`; `~^ ERROR homogeneous_aggregate: Ok(Homogeneous`; `~^ ERROR homogeneous_aggregate: Ok(Homogeneous`; `~^ ERROR homogeneous_aggregate: Ok(Homogeneous`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
