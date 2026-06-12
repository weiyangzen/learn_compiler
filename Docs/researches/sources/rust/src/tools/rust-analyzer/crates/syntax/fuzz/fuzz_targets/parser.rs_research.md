# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/fuzz/fuzz_targets/parser.rs

## Purpose
This fuzz target feeds arbitrary UTF-8 text into full parser checking.

## Important APIs/Data Structures
The harness uses `libfuzzer_sys::fuzz_target` and `syntax::fuzz::check_parser`. The input data is a raw byte slice supplied by libFuzzer.

## Control Flow
For each fuzz case, the harness attempts to interpret bytes as UTF-8. Valid UTF-8 strings are passed to `check_parser(text)`; invalid UTF-8 inputs are ignored.

## Dependencies
The file depends on `libfuzzer-sys` for the fuzz entry macro and on the `syntax` crate's `fuzz::check_parser` helper.

## Integration Points
This target exercises parser behavior through the syntax crate's fuzz support, making it a low-level robustness check for full parsing from scratch.

## Risks
The UTF-8 filter means byte patterns that are not valid Rust source text encoding are not exercised. The harness is intentionally tiny, so all semantic coverage depends on `check_parser`.

## Test/Build Signals
Build success proves the fuzz API is present. Fuzzing signal is absence of panics, assertion failures, or parser invariant violations while processing generated UTF-8 inputs.
