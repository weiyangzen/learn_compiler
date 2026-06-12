# Research: sources/rust/compiler/rustc_codegen_gcc/src/coverageinfo.rs

## Purpose

`coverageinfo.rs` provides the GCC backend implementation point for rustc's coverage instrumentation builder trait. In this version it is a stub.

## Important APIs/Data Structures

- `CoverageInfoBuilderMethods for Builder` is implemented.
- `add_coverage(&mut self, _instance: Instance<'tcx>, _kind: &CoverageKind)` is the only method in the file.
- The input types are `rustc_middle::ty::Instance` and `rustc_middle::mir::coverage::CoverageKind`.

## Control Flow

When MIR codegen asks the builder to add a coverage event, this implementation accepts the call and does nothing. No GCC values, globals, counters, maps, or calls are emitted.

## Dependencies

- Depends on `rustc_codegen_ssa::traits::CoverageInfoBuilderMethods` for the required trait shape.
- Depends on `Builder` from `builder.rs` as the implementor.
- Uses rustc MIR coverage types only at the signature level.

## Integration Points

- This file is called from generic MIR lowering when coverage instrumentation is present.
- It integrates structurally with rustc's coverage pipeline but not semantically, because no instrumentation is generated.

## Risks

- Coverage-enabled builds using this backend will silently miss coverage data.
- There is no diagnostic warning that coverage is unsupported.
- Downstream tools expecting coverage maps or counters will not receive usable artifacts from this path.

## Test/Build Signals

- `-Cinstrument-coverage` or equivalent coverage tests should reveal absent coverage counters/maps.
- A build-only signal is that coverage-enabled crates still compile because the trait method exists.
- Runtime coverage collection should show no useful data for code lowered through this backend.
