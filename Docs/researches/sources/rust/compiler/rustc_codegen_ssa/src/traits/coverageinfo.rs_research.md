# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/coverageinfo.rs

## Purpose
This file defines the backend builder hook for MIR coverage instrumentation.

## Important APIs/data structures
`CoverageInfoBuilderMethods<'tcx>` exposes `add_coverage(instance, kind)`, where `kind` is a MIR `CoverageKind` and `instance` is the monomorphized function instance.

## Control flow
Shared statement codegen calls this hook for `StatementKind::Coverage`. The trait allows backends to emit instrumentation or do nothing when unsupported.

## Dependencies
Dependencies are limited to MIR coverage metadata and `ty::Instance`.

## Integration points
`BuilderMethods` inherits this trait. `statement.rs` routes coverage statements to `FunctionCx::codegen_coverage`, which ultimately uses backend coverage support.

## Risks
Backends that no-op coverage must ensure tests/configuration know coverage is unsupported. Incorrect instance association can attribute counters to the wrong function.

## Test/build signals
Signals include coverage instrumentation tests, source-based coverage mapping tests, and backend-specific support or skip tests.
