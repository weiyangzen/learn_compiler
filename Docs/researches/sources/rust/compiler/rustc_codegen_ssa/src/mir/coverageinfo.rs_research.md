# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/coverageinfo.rs

## Purpose

`coverageinfo.rs` is the MIR codegen bridge for coverage instrumentation. It maps a MIR coverage statement's source scope back to the instance whose coverage mapping owns the counter or expression, then delegates emission to the backend.

## Important APIs and data structures

- `FunctionCx::codegen_coverage` is the only function in this file.
- Inputs are a backend builder, a `CoverageKind`, and the MIR `SourceScope`.
- The selected `Instance` is either an inlined instance from the source scope or the current `FunctionCx::instance`.

## Control flow

`codegen_coverage` checks whether the source scope came from an inlined body by calling `scope.inlined_instance(&self.mir.source_scopes)`. If present, it monomorphizes that inlined instance; otherwise it uses the current function instance. It then calls `bx.add_coverage(instance, kind)` so the backend can emit or record the coverage data.

## Dependencies

The file depends on `rustc_middle::mir::coverage::CoverageKind`, `SourceScope`, `FunctionCx::monomorphize`, and the `BuilderMethods` coverage hook.

## Integration points

- Used by MIR statement lowering when a coverage statement is encountered.
- Depends on source-scope metadata populated in the MIR body, especially inlining metadata.
- Feeds backend-specific coverage support through `add_coverage`, rather than encoding coverage format details here.

## Risks

- Incorrect inlined-instance selection would attribute counters to the wrong function, affecting coverage reports for inlined code.
- Coverage lowering assumes source scopes are accurate after monomorphization and MIR transformations.
- Backend implementations of `add_coverage` must agree with the instance identity chosen here.

## Test/build signals

Useful signals are coverage compiletests involving inlined functions, generic functions, and normal non-inlined functions. Build signals include successful instrumentation builds and coverage report consistency when MIR inlining is enabled.
