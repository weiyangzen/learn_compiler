# Research: sources/rust/src/tools/clippy/tests/ui/manual_try_fold.rs
## Purpose
This Rust source is a Clippy UI test that checks `fold` closures that manually propagate `Option`/`Result`-like residuals and should use `try_fold`. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_try_fold.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 146 lines and 4 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_try_fold`, `unnecessary_fold`.
- Crate attributes/directives: `allow(clippy::unnecessary_fold, unused); warn(clippy::manual_try_fold); feature(try_trait_v2); feature(try_trait_v2_residual)`.
- Local definitions: struct `NotOption`, struct `NotOptionResidual`, struct `NotOptionButWorse`, struct `NotOptionButWorseResidual`, struct `Foo`, struct `Fold`, trait `Bar`, fn `from_residual`, fn `from_output`, fn `branch`, fn `main`, fn `msrv_too_low`, fn `msrv_juust_right`, fn `fold`.
- Notable APIs and syntax under test: `try_fold`, `fold`, `todo!`, `Option`.

## Control Flow
- Execution is organized around fn `from_residual`, fn `from_output`, fn `branch`, fn `main`, fn `msrv_too_low`, fn `msrv_juust_right`, fn `fold`.
- Local types (struct `NotOption`, struct `NotOptionResidual`, struct `NotOptionButWorse`, struct `NotOptionButWorseResidual`, struct `Foo`, struct `Fold`, trait `Bar`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `4` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::ops::{ControlFlow, FromResidual, Residual, Try}, proc_macros.
- depends on compiletest auxiliary crates: //@aux-build:proc_macros.rs.
- requires feature gates: try_trait_v2, try_trait_v2_residual.
- Compiletest directives present in the file: `//@aux-build:proc_macros.rs` | `//@no-rustfix`.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_try_fold`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_try_fold.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `manual_try_fold` diagnostics at 4 annotated location(s).
