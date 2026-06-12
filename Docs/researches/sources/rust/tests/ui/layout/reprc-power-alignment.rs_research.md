# Research: sources/rust/tests/ui/layout/reprc-power-alignment.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `Floats`, struct `Floats2`, struct `Floats3`, struct `Floats4`, struct `Floats5`, struct `FloatAgg1`, struct `FloatAgg2`, struct `FloatAgg3`, struct `FloatAgg4`, struct `FloatAgg5`, struct `FloatAgg6`, struct `FloatAgg7`, struct `A`, struct `B`, plus 13 more. Representation attributes present: `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`, `repr(C)`. Relevant crate/item attributes include `feature(no_core)`, `no_core`, `no_std`, `crate_type = "lib"`, `warn(uses_power_alignment)`, `repr(C)`, `repr(C)`, `repr(C)`.

Key declared items:
- `struct Floats`
- `struct Floats2`
- `struct Floats3`
- `struct Floats4`
- `struct Floats5`
- `struct FloatAgg1`
- `struct FloatAgg2`
- `struct FloatAgg3`
- `struct FloatAgg4`
- `struct FloatAgg5`
- `struct FloatAgg6`
- `struct FloatAgg7`
- ... plus 15 more.

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `use minicore::*`
- `extern crate minicore`
- `feature no_core`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- auxiliary-crate compilation order and crate metadata are part of the test surface.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `NOTE: the "power" alignment rule is infectious to nested struct fields.`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
