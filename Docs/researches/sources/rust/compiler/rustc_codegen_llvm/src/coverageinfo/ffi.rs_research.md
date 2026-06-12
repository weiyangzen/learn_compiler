# Research: sources/rust/compiler/rustc_codegen_llvm/src/coverageinfo/ffi.rs

## Purpose

`coverageinfo/ffi.rs` defines the Rust-side FFI data structures that mirror LLVM's coverage mapping C++ types. These structs and enums are passed to LLVM wrapper functions when writing coverage mapping buffers. The file intentionally contains no codegen logic; its job is ABI layout compatibility.

## Important APIs and Data Structures

- `CounterKind` mirrors `LLVMRustCounterKind` and LLVM coverage counter kinds: zero, counter reference, and expression.
- `Counter` mirrors `LLVMRustCounter` / `llvm::coverage::Counter`; `Counter::ZERO` is the canonical zero counter.
- `ExprKind` mirrors `LLVMRustCounterExprKind`, with subtract and add variants.
- `CounterExpression` mirrors `LLVMRustCounterExpression`.
- `CoverageSpan` mirrors `LLVMRustCoverageSpan` and stores local file ID plus 1-based line/column coordinates.
- `CodeRegion`, `ExpansionRegion`, and `BranchRegion` mirror LLVM coverage region records.

All public types are `#[repr(C)]` and derive basic copy/clone/debug traits as appropriate.

## Control Flow

There is no runtime control flow beyond the `Counter::ZERO` associated constant. The operational flow is external: map-generation code fills these structs, `llvm_cov.rs` passes their slices as pointer/length pairs to LLVM wrapper functions, and LLVM serializes them into coverage mapping bytes.

## Dependencies

The file has no external imports. Its dependencies are contractual rather than lexical: field order, enum discriminants, and integer widths must match the corresponding declarations in the LLVM wrapper layer and LLVM's coverage mapping implementation.

## Integration Points

`coverageinfo/mapgen/covfun.rs` creates `Counter`, `CounterExpression`, `CodeRegion`, and `BranchRegion` values from rustc MIR coverage data. `coverageinfo/mapgen/spans.rs` creates `CoverageSpan` values. `coverageinfo/llvm_cov.rs` groups region vectors in `Regions` and passes them into `LLVMRustCoverageWriteFunctionMappingsToBuffer`.

## Risks

Any layout mismatch with the C++ side is memory-unsafe or semantically corrupt. Enum discriminant changes are particularly risky because Rust will still compile while LLVM interprets the values differently. `CoverageSpan::end_col` has a high-bit convention used by LLVM for gap regions; callers must ensure ordinary regions keep that bit unset.

## Test/Build Signals

The strongest signal is coverage map generation accepted by `llvm-cov`. Unit or compile-time layout assertions in the wrapper layer would be valuable if present. End-to-end `-Cinstrument-coverage` tests should fail quickly if counters, expressions, or region tables are serialized incorrectly.
