# Research: sources/rust/compiler/rustc_llvm/llvm-wrapper/CoverageMappingWrapper.cpp

## Purpose

`CoverageMappingWrapper.cpp` exposes LLVM coverage mapping and instrumentation-profile helpers through a stable C ABI for Rust codegen. It converts Rust-side FFI structs into LLVM coverage data structures, writes encoded coverage sections into Rust-owned string buffers, creates PGO function-name globals, hashes profile bytes, and returns coverage section or variable names.

## Important APIs and Data Structures

- `LLVMRustCounterKind`, `LLVMRustCounter`, `LLVMRustCounterExprKind`, and `LLVMRustCounterExpression` mirror LLVM coverage counter enums and expressions for FFI.
- `LLVMRustCoverageSpan`, `LLVMRustCoverageCodeRegion`, `LLVMRustCoverageExpansionRegion`, and `LLVMRustCoverageBranchRegion` must match Rust structs in `rustc_codegen_llvm::coverageinfo::ffi`.
- `fromRust(LLVMRustCounter)` maps zero, counter-reference, and expression counters to `coverage::Counter`.
- `fromRust(LLVMRustCounterExprKind)` maps add/subtract expression kinds to LLVM's `CounterExpression::ExprKind`.
- `LLVMRustCoverageWriteFilenamesToBuffer` writes the coverage filename table.
- `LLVMRustCoverageWriteFunctionMappingsToBuffer` writes encoded counter expressions and mapping regions.
- `LLVMRustCoverageCreatePGOFuncNameVar`, `LLVMRustCoverageHashBytes`, and section-name functions wrap LLVM instrumentation-profile utilities.

## Control Flow

The filename writer validates that filename pointer and length arrays have equal lengths, copies the input strings into a `SmallVector<std::string>`, constructs a `CoverageFilenamesSectionWriter`, and writes into `RawRustStringOstream`.

The function mapping writer converts each Rust expression into `coverage::CounterExpression`, then appends code regions, expansion regions, and branch regions to a single `MappingRegions` vector. It constructs `CoverageMappingWriter` from virtual file IDs, converted expressions, and mapping regions, then writes encoded bytes to the Rust output buffer.

The section-name helpers compute object-format-specific instrumentation section names from the module target triple and stream them into Rust strings. Invalid enum values call `report_fatal_error`.

## Dependencies

- Includes `LLVMWrapper.h` for common FFI declarations, `RawRustStringOstream`, `RustStringRef`, and LLVM wrapping helpers.
- Uses LLVM coverage headers: `CoverageMapping.h`, `CoverageMappingWriter.h`, and `InstrProf.h`.
- Uses LLVM IR `Module`/`Function`, `ArrayRef`, `SmallVector`, `StringRef`, and target triple utilities.
- Depends on exact layout agreement with Rust FFI structs in `rustc_codegen_llvm::coverageinfo::ffi`.

## Integration Points

- Called by Rust codegen when emitting `-Cinstrument-coverage` metadata and profiling data.
- Uses `RawRustStringOstream` to append encoded LLVM output into Rust-owned buffers without exposing C++ containers across FFI.
- `LLVMRustCoverageCreatePGOFuncNameVar` integrates Rust-generated LLVM functions with LLVM's PGO naming scheme.
- Section and variable name wrappers let Rust side place coverage globals into the same sections LLVM expects for the target object format.

## Risks

- FFI struct layout drift between Rust and C++ is the highest risk; fields, enum discriminants, integer widths, and ordering must remain synchronized.
- The code copies filename data but treats other slices as valid raw pointer plus length pairs; callers must uphold lifetime and bounds requirements.
- Invalid enum discriminants abort through `report_fatal_error`, so Rust must validate or construct only known variants.
- LLVM coverage APIs may change version-to-version, requiring wrapper updates when the bundled LLVM changes.
- Mapping region ordering and counter IDs must match Rust codegen's expectations or coverage reports become incorrect.

## Test and Build Signals

- Native compilation of `rustc_llvm` verifies LLVM coverage headers and APIs still match this wrapper.
- Rust coverage UI tests and instrument-coverage run-make tests verify emitted coverage maps can be consumed by LLVM tools.
- FFI layout tests or compile-time assertions on the Rust side are important signals for struct compatibility.
- Target-specific coverage tests exercise object-format-specific section names.
