# Research: sources/rustc_codegen_gcc/tools/check_intrinsics_duplicates.py

## Purpose

This maintenance script detects duplicate LLVM intrinsic translations between manually maintained and generated intrinsic mapping files.

## Important APIs and Data Structures

Important APIs are `check_duplicates`, file reads of `src/intrinsic/llvm.rs` and `src/intrinsic/archs.rs`, line parsing for quoted match arms, an `intrinsics_map`, and process exit status through `sys.exit`.

## Control Flow

The script parses generated mappings first, scans the manual `let gcc_name = match name {` block, reports duplicates or mismatched translations, and exits nonzero on errors or missing expected content.

## Dependencies

It depends on Python, the exact Rust source formatting of the intrinsic mapping files, and the generated arch intrinsic file.

## Integration Points

It integrates with intrinsic maintenance after running `generate_intrinsics.py` and before accepting manual LLVM intrinsic mappings.

## Risks

Risks include brittle quote-count parsing, false negatives if formatting changes, and reading paths relative to the wrong working directory.

## Test and Build Signals

The signal is exit status 0 when no duplicate manual/generated intrinsic translation is found.
