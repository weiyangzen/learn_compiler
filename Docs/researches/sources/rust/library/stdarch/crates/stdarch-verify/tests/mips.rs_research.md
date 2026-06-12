# Research: sources/rust/library/stdarch/crates/stdarch-verify/tests/mips.rs

## Purpose

This file is a verification test for Rust MIPS MSA intrinsic metadata. It compares the Rust-side intrinsic table emitted by `stdarch_verify::mips_functions!` against C builtin declarations embedded from `../mips-msa.h`, checking signature shape, immediate arguments, target features, instruction names, and runtime-test coverage.

## Important APIs/Data Structures

- `Function` mirrors the generated Rust intrinsic metadata: name, argument types, return type, target feature, asserted instructions, source file, required const-argument positions, test presence, and docs.
- `Type` models Rust primitive, pointer, vector, tuple, and never types used by the generated table.
- `MsaTy` models MIPS MSA C builtin declaration types, including vector families, scalar types, immediate ranges, `void`, and `void *`.
- `MsaIntrinsic` stores a parsed C builtin: Rust-style id, argument types, return type, and expected instruction mnemonic.
- `TryFrom<&'static str> for MsaIntrinsic` parses each header declaration line into structured data and normalizes `__builtin_msa_*` names to Rust intrinsic names.
- `verify_all_signatures` is the test entry point.
- `matches` performs the per-intrinsic comparison.

## Control Flow

`verify_all_signatures` reads `HEADER`, skips empty lines, parses every C declaration into an `MsaIntrinsic`, and inserts it into a `HashMap` keyed by normalized intrinsic id. It then iterates over all generated Rust `FUNCTIONS`.

For each Rust function, it first reports missing runtime tests unless the name is in a small explicit skip list. It skips non-MSA entries such as `break_`, looks up the matching parsed MIPS intrinsic, calls `matches`, prints any mismatch, tracks validity, and finally asserts that all checks passed.

`matches` validates return voidness, argument count, argument type mapping, const-immediate positions, `target_feature == Some("msa")`, and instruction assertion coverage. Instruction comparison normalizes `.` to `_` before comparing the generated Rust `assert_instr` mnemonic with the header-derived instruction name.

## Dependencies

- `stdarch_verify::mips_functions!` supplies the Rust intrinsic metadata table.
- `include_str!("../mips-msa.h")` supplies the C declaration source used as the external reference.
- Standard-library `HashMap`, conversion traits, string parsing, and test framework are used directly.
- The file is intentionally self-contained for type mapping; it defines local `Type` and `MsaTy` enums rather than importing production intrinsic types.

## Integration Points

- Integrated into the `stdarch-verify` crate test suite as a `#[test]`.
- Couples the generated Rust MSA intrinsic catalog to the checked-in MIPS MSA header declarations.
- The generated `Function` schema must stay compatible with the macro output.
- Instruction names in Rust intrinsic implementations must stay aligned with the parser's normalization rules.

## Risks

- The header parser assumes a narrow declaration grammar: return type before first whitespace, builtin id before `(`, and comma-separated argument type strings. Header formatting changes can break parsing.
- The immediate-range types are all mapped to Rust `i32`, so range correctness depends on `required_const` and implementation-level validation elsewhere.
- `line.find(')')` uses the first closing parenthesis, which is fine for the current declaration format but fragile if declarations grow more complex.
- The runtime-test skip list is technical debt; adding intrinsics without tests can be hidden if the skip list expands.
- Instruction comparison checks only `rust.instrs[0]`, so multi-instruction or alternative-codegen assertions are not deeply validated here.

## Test/Build Signals

- Primary signal is the `verify_all_signatures` unit test.
- Failure output reports missing runtime tests, missing MIPS definitions, signature mismatches, const mismatch, wrong target feature, or missing/wrong instruction assertions.
- The file requires the generated `stdarch_verify::mips_functions!` metadata and the checked-in `mips-msa.h` to compile.
