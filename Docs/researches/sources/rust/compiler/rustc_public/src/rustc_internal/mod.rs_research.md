# Research: sources/rust/compiler/rustc_public/src/rustc_internal/mod.rs

## Purpose
This feature-gated module exposes unstable bridging APIs between rustc internal types and `rustc_public` stable types, plus driver macros for running analyses after rustc analysis.

## Important APIs/data structures
Public functions include `stable`, `internal`, `crate_num`, and `run`. Internal `with_bridge` exposes mutable bridge tables and compiler context. Exported macros include `run!`, `run_with_tcx!`, `optional!`, and `run_driver!`. The nested `pretty` module is also exported.

## Control flow
`run` builds a `CompilerCtxt` and empty `Tables`, wraps them in `CompilerInterface`, and executes through compiler-interface TLS. `stable` and `internal` borrow bridge state and convert values via `Stable` or `RustcInternal`. `run_driver!` defines a `Callbacks` implementation, invokes `rustc_driver::run_compiler`, runs the callback after analysis inside `rustc_internal::run`, stores `ControlFlow`, and maps compiler/callback outcomes to `CompilerError`.

## Dependencies
The module depends on rustc `TyCtxt`, `rustc_driver`, `rustc_interface`, bridge `Tables` and `CompilerCtxt`, conversion traits, `CompilerInterface`, and the public `Error`/`CompilerError` types.

## Integration points
Tools that compile a crate and inspect stable MIR use `run!` or `run_with_tcx!`. Internal rustc tools can use `stable` and `internal` for direct conversion around `TyCtxt`.

## Risks
The module is explicitly unstable and excluded from semver. Macros expose rustc driver internals and depend on callback timing after analysis. `run_driver!` groups several failure modes under `CompilerError::Failed`, and `unwrap` inside `after_analysis` assumes TLS setup succeeds.

## Test/build signals
Feature-gated builds with `rustc_internal` should compile the macros. Driver tests should cover skipped compiler runs, callback continuation/interruption, `run_with_tcx`, conversion round trips, and nested-run behavior.
