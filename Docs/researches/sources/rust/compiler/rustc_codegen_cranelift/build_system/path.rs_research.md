# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/path.rs

## Purpose

`path.rs` centralizes source, download, build, and dist paths for the build system and provides a small relative-path abstraction.

## Important APIs/Data Structures

Important data structures are `Dirs { source_dir, download_dir, build_dir, dist_dir, frozen }`, private `PathBase`, and `RelPath { base, suffix }` with constructors `RelPath::source`, `RelPath::build`, and `to_path`.

## Control Flow

Callers create `RelPath` constants for source-root or build-root-relative assets. At use time, `to_path` joins the suffix to the corresponding base path from `Dirs`.

## Dependencies

Dependencies are only `std::path::PathBuf` and the caller-provided directory values.

## Integration Points

It integrates with `CargoProject`, repository downloads, patched source locations, example build output, stdlib source copies, ABI Cafe, tests, and benchmarks.

## Risks

Risks are simple but important: suffixes are static and unchecked, so a wrong base or current directory can place outputs in unexpected trees. `frozen` is stored in `Dirs` although path conversion does not use it.

## Test/Build Signals

Signals are commands honoring `--out-dir` and `--download-dir`, generated output appearing under the intended build/dist trees, and no hard-coded path duplication in callers.
