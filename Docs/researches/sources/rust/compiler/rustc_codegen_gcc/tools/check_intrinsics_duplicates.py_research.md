# Research: sources/rust/compiler/rustc_codegen_gcc/tools/check_intrinsics_duplicates.py

## Purpose

`check_intrinsics_duplicates.py` checks that manually translated LLVM intrinsics in `src/intrinsic/llvm.rs` are not duplicated by generated architecture mappings in `src/intrinsic/archs.rs`.

## Important APIs/Data Structures

The main API is `check_duplicates() -> int`. It builds `intrinsics_map` from quoted match lines in the generated file, scans the manual match arm block starting at `let gcc_name = match name {`, collects duplicate or conflicting translations, prints diagnostics, and returns a process status. The module entry point calls it through `sys.exit`.

## Control Flow

Control flow reads both source files, parses simple quoted string patterns, aborts if expected markers are absent, compares LLVM intrinsic names and GCC translations, prints all duplicate errors, and exits nonzero when duplicates are found.

## Dependencies

Dependencies are Python's `sys`, the repository-relative files `src/intrinsic/llvm.rs` and `src/intrinsic/archs.rs`, and the generated code format produced by `generate_intrinsics.py`.

## Integration Points

The tool integrates with maintenance of the intrinsic mapping tables. It is intended to run from the rustc_codegen_gcc directory where the relative paths resolve.

## Risks

Risks include fragile string parsing, format drift in the Rust match arms, and missing conflicts when generated/manual files change structure without changing semantics.

## Test/Build Signals

Signals are a zero exit status after regenerating intrinsic mappings and clear error output naming duplicated intrinsics when manual entries should be removed or reconciled.
