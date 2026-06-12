# Research: sources/rust/src/tools/clippy/tests/ui/ref_as_ptr.rs
## Purpose
- This source is a focused Clippy UI coverage for `ref_as_ptr`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 8 expects `ref_as_ptr` near `f(&1u8 as *const _);`; line 10 expects `ref_as_ptr` near `f(&2u32 as *const u32);`; line 12 expects `ref_as_ptr` near `f(&3.0f64 as *const f64);`; line 15 expects `ref_as_ptr` near `f(&4 as *const _ as *const f32);`.

## Important APIs/Data Structures
- Primary lint surface: `ref_as_ptr`.
- Suppressed helper lints: `unnecessary_mut_passed`, `needless_lifetimes`.
- Defined functions, types, constants, or macros include `f`, `main`, `_msrv_1_75`, `_msrv_1_76`, `foo`, `bar`, `baz`, `X`, `Y`, `FOO`.
- Important APIs and operations exercised include `main`, `f`, `std::array::from_fn`, `Box::new`, `String::new`, `_msrv_1_75`, `_msrv_1_76`, `foo`, `bar`, `baz`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Expected behavior is tied to ``ref_as_ptr``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 47 `//~` expectation marker(s) for `ref_as_ptr`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

