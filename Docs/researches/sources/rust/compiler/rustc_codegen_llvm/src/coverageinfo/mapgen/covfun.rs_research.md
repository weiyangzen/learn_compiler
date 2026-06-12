# Research: sources/rust/compiler/rustc_codegen_llvm/src/coverageinfo/mapgen/covfun.rs

## Purpose

`coverageinfo/mapgen/covfun.rs` prepares and emits coverage mapping records for individual functions. It converts MIR coverage data into LLVM FFI counter expressions and region tables, creates local file mappings, serializes the function mapping through LLVM, and places the resulting record in the covfun linker section.

This file handles the per-function half of coverage map generation; `mapgen.rs` orchestrates CGU-level filename tables and calls into it.

## Important APIs and Data Structures

- `CovfunRecord` stores a function's mangled name, source hash, used/unused status, local file mapping, counter expressions, and region tables.
- `CovfunRecord::all_source_files` exposes files needed by the function for global table construction.
- `prepare_covfun_record` builds the intermediate record from `FunctionCoverageInfo` and `CoverageIdsInfo`.
- `counter_for_term` maps MIR `CovTerm` to FFI `Counter`.
- `prepare_expressions` maps MIR `Expression` values into FFI `CounterExpression`s.
- `fill_region_tables` populates code and branch region vectors.
- `generate_covfun_record` serializes and emits the final LLVM global.

## Control Flow

`prepare_covfun_record` obtains MIR coverage info and coverage IDs for an instance. It converts expressions first, initializes `CovfunRecord`, fills region tables, and drops the function if no regions remain. For unused functions, `source_hash` is set to zero and counters later become zero counters.

`fill_region_tables` defines a `counter_for_bcb` closure that either resolves a basic coverage block term or returns zero for unused functions. It currently assumes a function's mappings are all in one source file and selects the first mapping's file as the local file entry. It optionally discards all spans under a coverage debug option. For every mapping, it converts the span to coordinates and pushes either a `CodeRegion` or `BranchRegion`; expansion regions are explicitly not yet filled.

`generate_covfun_record` resolves the local file table into global file IDs, serializes mappings through `llvm_cov::write_function_mappings_to_buffer`, hashes the mangled name, creates a packed record containing name hash, mapping length, source hash, filename-table hash, and bytes, then emits a `linkonce_odr hidden` global in the covfun section. Used functions get a `"u"` suffix in the variable name to avoid linkers discarding the used copy when an unused copy exists.

## Dependencies

The file depends on MIR coverage data structures, `TyCtxt`, source spans, target comdat support, local `ffi`, `llvm_cov`, `spans`, `GlobalFileTable`, and `VirtualFileMapping`.

## Integration Points

`mapgen::finalize` calls `prepare_covfun_record` and `generate_covfun_record`. `spans.rs` validates span coordinates. `llvm_cov.rs` serializes the region vectors and provides hashing/section names. The emitted globals are retained by `CodegenCx::add_used_global`.

## Risks

The single-source-file assumption is called out in code and may be wrong for more complex macro/expansion cases. Skipped spans can produce functions with no regions, which are dropped. Unused functions intentionally zero counters and source hashes, so tools must distinguish them by record metadata. Region coordinate validity is essential because `llvm-cov` fatally rejects malformed ordering.

## Test/Build Signals

Tests should cover code and branch mappings, used and unused functions, multiple CGUs, comdat-supporting targets, discarded spans, empty mappings, expression counters, and source hash behavior. End-to-end `llvm-cov` output is the most important signal, with IR snapshots useful for covfun global names, linkage, section, alignment, and packed record layout.
