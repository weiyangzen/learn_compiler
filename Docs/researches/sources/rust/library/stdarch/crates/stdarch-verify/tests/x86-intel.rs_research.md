# Research: sources/rust/library/stdarch/crates/stdarch-verify/tests/x86-intel.rs

## Purpose

This file verifies Rust x86/x86_64 intrinsic metadata against Intel Intrinsics Guide XML data. It checks signatures, const-immediate annotations, target-feature annotations, Intel documentation links, architecture-specific availability, and optionally emits a missing-intrinsics checklist.

## Important APIs/Data Structures

- `Function` is the generated Rust intrinsic metadata schema emitted by `stdarch_verify::x86_functions!`.
- `Type` models Rust-visible intrinsic types: scalars, SIMD vectors, mask registers, enum-like operand types, pointers, `CpuidResult`, `Ordering`, tuple, and never.
- `Data`, `Intrinsic`, `Parameter`, `Return`, and `Instruction` are `serde::Deserialize` structs mapping Intel XML elements and attributes.
- `verify_all_signatures` drives the verification test.
- `print_missing` can generate grouped markdown for Intel intrinsics not represented in Rust when `GENERATE_MISSING_X86_MD` is enabled.
- `check_target_features` normalizes Intel CPUID names and compares them with Rust `target_feature` metadata.
- `matches` checks a Rust function against one Intel XML intrinsic overload.
- `pointed_type` infers the intended pointee type for Intel `void*` parameters.
- `equate` normalizes Intel type spellings and compares them to the local `Type` enum.

## Control Flow

The test loads `../../../intrinsics_data/x86-intel.xml`, deserializes it with `quick_xml`, and groups Intel entries by intrinsic name. It then iterates through generated Rust `FUNCTIONS`.

For each Rust intrinsic, it reports missing runtime tests unless the intrinsic is in a long explicit exception list. It skips Rust intrinsics that Intel does not define, AMD-specific families, and selected features not yet present in the Intel guide. For remaining entries, it removes matching Intel overloads from the map and accepts the Rust intrinsic if any overload passes `matches`.

`matches` first validates target features, optionally reports instruction-list divergence, validates return type and argument types through `equate`, rejects inappropriate bare 64-bit types in non-`x86_64` files, and checks that documentation contains a recognized Intel guide URL and references the intrinsic name.

## Dependencies

- `stdarch_verify::x86_functions!` supplies generated Rust intrinsic metadata.
- `quick_xml::de::from_reader` and `serde::Deserialize` parse the Intel XML fixture.
- `../../../intrinsics_data/x86-intel.xml` is the external reference fixture.
- Standard collections (`HashMap`, `HashSet`, `BTreeMap`) organize overloads, feature sets, and generated missing lists.
- File and buffered I/O are used only for optional missing-list generation.

## Integration Points

- Runs as part of the `stdarch-verify` test suite.
- Validates contracts between Rust intrinsic definitions, Intel's XML guide, target-feature strings, docs, and runtime tests.
- `GENERATE_MISSING_X86_MD` integrates with `../core_arch/missing-x86.md` generation when manually toggled.
- The recognized Intel URL list encodes accepted documentation-link formats.
- The target-feature normalizer maps Intel names such as `AVX512IFMA52`, `XSS`, and Key Locker strings to Rust feature names.

## Risks

- Intel XML can contain guide bugs or lag newer instruction families; the file carries many manual exceptions to account for this.
- Feature comparison is exact after normalization, so new LLVM or Rust target-feature requirements may need explicit logic.
- `pointed_type` infers `void*` pointee types from intrinsic names and CPUID families, which is necessarily heuristic.
- The runtime-test skip list is large and can mask test-coverage gaps.
- `PRINT_INSTRUCTION_VIOLATIONS` and `GENERATE_MISSING_X86_MD` are compile-time constants, so instruction drift and missing-list generation are opt-in signals rather than default hard gates.
- The test removes matched Intel names from the map; overload handling depends on at least one overload satisfying the Rust signature.

## Test/Build Signals

- Primary signal is `verify_all_signatures`.
- Failures include missing Intel definitions, target-feature mismatches, return/argument mismatch, const-immediate mismatch, unsupported pointer inference, invalid docs links, and questionable 64-bit availability.
- Optional generated output can update `missing-x86.md`, but it is disabled by default.
- The test requires `serde`, `quick_xml`, the generated x86 metadata macro, and the Intel XML fixture.
