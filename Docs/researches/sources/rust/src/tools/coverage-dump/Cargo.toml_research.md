# Research: sources/rust/src/tools/coverage-dump/Cargo.toml

## Purpose
This manifest defines the `coverage-dump` Rust tool crate. In this subset, the tool is important because compiletest coverage-map and coverage-run tests invoke it to dump LLVM coverage mappings and demangle symbols for `llvm-cov`.

## Important APIs/Data Structures
- Package metadata declares `name = "coverage-dump"`, version `0.1.0`, and Rust edition 2021.
- Dependencies include `anyhow`, `itertools`, `leb128`, `md-5` under the local name `md5`, `miniz_oxide`, `regex`, and `rustc-demangle`.

## Control Flow
Cargo uses this manifest to resolve and build the `coverage-dump` binary/library targets defined elsewhere in the crate. There is no executable control flow in the manifest itself.

## Dependencies
The dependency set suggests the tool parses binary coverage data, handles LEB128 encodings, computes MD5 hashes, decompresses data, matches text with regexes, and demangles Rust symbols.

## Integration Points
`compiletest/src/runtest/coverage.rs` expects a configured `coverage_dump_path`. It runs the tool directly on LLVM IR for coverage-map tests and passes it to `llvm-cov show` as an external demangler using `--Xdemangler`.

## Risks
- Dependency version changes can affect output stability, especially demangling and parsing.
- The manifest alone does not pin a binary name beyond package convention; bootstrap/build configuration must provide the expected tool path.
- Coverage tests depend on this crate being built before compiletest coverage modes run.

## Test/Build Signals
Build success for the `coverage-dump` package is the primary manifest signal. Downstream signals are successful compiletest coverage-map dumps and successful `llvm-cov` demangling in coverage-run tests.
