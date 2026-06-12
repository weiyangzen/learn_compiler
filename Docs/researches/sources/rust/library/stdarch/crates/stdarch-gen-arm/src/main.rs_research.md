# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/main.rs

## Purpose

`main.rs` is the executable entry point for the ARM stdarch generator. It discovers YAML spec files, deserializes generator inputs, expands intrinsic variants, optionally generates SVE load/store tests, and writes formatted Rust source files into the expected core_arch output tree or stdout.

## Important APIs and Data Structures

- `main() -> Result<(), String>` coordinates argument parsing, YAML loading, intrinsic variant generation, optional test generation, and final file generation.
- `parse_args()` validates `INPUT_DIR [OUTPUT_DIR]`, infers a default output directory relative to the current executable when possible, and returns all `.yml` files under the input tree.
- `generate_file(generated_input, out)` writes the generated file header, conditional NEON imports, and formatted intrinsic token output.
- `format_code(output, input)` runs `rustfmt` as a subprocess and writes its stdout to the selected writer.
- `make_output_filepath()`, `make_tests_filepath()`, and `make_filepath()` derive output paths from `.../<feature>/<arch>.spec.yml`.
- The internal test module validates path inference and expected panics for malformed source paths.

## Control Flow

`main()` starts by calling `parse_args()`. Each discovered YAML file is opened, parsed as `input::GeneratorInput`, and converted to generated intrinsic variants by calling `generate_variants()` on each input intrinsic. Variant groups are sorted by generated function name, flattened, and kept with their context and source path.

If the context requests load/store tests, `main()` filters the generated intrinsics into `Test::Load` and `Test::Store` groups and delegates to `load_store_tests::generate_load_store_tests()`, passing the output path derived from the input file. The final pass opens the generated implementation output file or stdout and calls `generate_file()`.

`parse_args()` enforces one or two command-line arguments and walks the input directory with `WalkDir`, collecting every file whose name ends in `.yml`. `make_filepath()` reverses input path components, extracts feature and architecture stem, strips `.spec.yml`, and appends either `generated.rs` or `ld_st_tests_<arch>.rs`.

## Dependencies

This file declares the generator modules for assertions, big-endian handling, contexts, expressions, suffixes, input parsing, intrinsics, load/store tests, matching, predication, type kinds, wildcards, and wild strings. Runtime dependencies include `serde_yaml`, `walkdir`, `itertools`, `quote`, filesystem I/O, and `rustfmt` through `std::process::Command`.

## Integration Points

The executable expects spec input shaped like `INPUT_DIR/<feature>/<arch>.spec.yml` and emits implementation files shaped like `<OUTPUT_DIR>/<arch>/<feature>/generated.rs`. Load/store tests use the same path derivation and are emitted as `<OUTPUT_DIR>/<arch>/<feature>/ld_st_tests_<arch>.rs`. The generated source imports `super::*`, conditionally imports AArch64 NEON types, and expects `stdarch_test::assert_instr` in test builds.

## Risks

Argument validation uses `assert!`, so invalid usage panics rather than returning structured CLI errors. Output path derivation assumes UTF-8 filenames and the documented `<feature>/<arch>.spec.yml` layout. `format_code()` assumes `rustfmt` is available and does not inspect the rustfmt exit status beyond collecting stdout. The default output path is inferred from `current_exe()` and may silently fall back to stdout behavior if it cannot find the expected relative directory.

## Test and Build Signals

Build signals include the generator crate compiling with `#![feature(pattern)]` and all declared modules resolving. Unit tests validate output path inference for documented, nested, and extra-extension inputs plus malformed path panics. End-to-end signals are successful YAML deserialization, generated variants sorting and flattening without errors, created output files under the expected tree, rustfmt-formatted generated code, and optional load/store test files being emitted when requested by context.
