# Research: sources/rust/compiler/rustc_codegen_llvm/src/coverageinfo/mapgen.rs

## Purpose

`coverageinfo/mapgen.rs` finalizes LLVM coverage map data for a codegen unit. It gathers per-function coverage records, builds the CGU-wide filename table, emits one covfun record per function, and emits the covmap record containing the filename table and coverage mapping version.

This is the top-level driver for embedding Rust coverage metadata into LLVM coverage sections understood by `llvm-cov`.

## Important APIs and Data Structures

- `finalize(cx)` is the public entry point.
- `CovmapVersion` models supported LLVM coverage mapping versions; currently `Version7 = 6`.
- `GlobalFileTable` maps stable source file IDs to path strings, owns the encoded filename buffer, and stores its hash.
- `GlobalFileId` indexes the CGU filename table.
- `LocalFileId` indexes one function's local file table.
- `VirtualFileMapping` maps local per-function file IDs to `SourceFile`s and resolves them into global IDs.
- `generate_covmap_record` emits the `__llvm_covmap` global.
- Submodules `covfun`, `spans`, and `unused` provide per-function generation, span conversion, and dead-code coverage support.

## Control Flow

`finalize` first asks LLVM for the coverage mapping version and asserts that it is the supported version. If coverage context is absent, it returns. It obtains all used instrumented instances from `coverage_cx`, sorts them by symbol name for deterministic filename table construction, converts them into `CovfunRecord`s, and in the designated dead-code CGU also adds unused functions.

If no covfun records remain, `finalize` returns without emitting a covmap record because an empty covmap can make `llvm-cov` fail. Otherwise it builds a `GlobalFileTable` from every source file referenced by all covfun records, emits each covfun record, and then emits the covmap record.

`GlobalFileTable::build` deduplicates source files by stable ID, uses embeddable/remapped coverage paths, prepends the working directory as the base directory required by newer coverage formats, serializes the table through LLVM, and hashes the encoded bytes. `generate_covmap_record` constructs a header of four target-endian `u32`s plus the filename buffer, stores it in the LLVM-provided covmap section, sets private linkage and 8-byte alignment, and adds it to `llvm.used`.

## Dependencies

The file depends on `rustc_span` source file and remapping APIs, `FxIndexMap`, `IndexVec`, LLVM constant/codegen traits, local `llvm_cov`, `covfun`, and `llvm` wrappers.

## Integration Points

`context.rs` stores the optional coverage context and exposes `coverage_cx`. `covfun.rs` prepares and emits individual function records. `llvm_cov.rs` serializes filename buffers and provides section/global names. The final globals are retained through `CodegenCx::add_used_global`.

## Risks

Coverage format version drift is guarded by a panic, so upgrading LLVM coverage versions requires code changes. File table ordering is deterministic by function sorting but not explicitly sorted within `GlobalFileTable`; changing iteration order can affect snapshots. Empty covmap emission is intentionally avoided to prevent `llvm-cov` failures. Path remapping must preserve user-intended coverage paths.

## Test/Build Signals

Signals include `-Cinstrument-coverage` builds, `llvm-cov` report generation, tests with multiple CGUs, dead-code coverage, path remapping, doctests, empty-CGU scenarios, and snapshot tests for `.coverage-map` output. Version assertion failures indicate LLVM wrapper/backend mismatch.
