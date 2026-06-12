# Research: sources/rust/library/stdarch/crates/stdarch-gen-hexagon-scalar/src/main.rs

## Purpose

This file is the executable entry point for the Hexagon scalar intrinsic generator in `stdarch`. It reads the local LLVM-derived `hexagon_protos.h` header, extracts scalar non-HVX Q6 intrinsic metadata, and emits `../core_arch/src/hexagon/scalar.rs` containing Rust wrappers, LLVM intrinsic declarations, documentation comments, feature attributes, immediate-operand checks, and test-time instruction assertions.

The generator is intentionally specialized to the scalar Hexagon header format. It skips prototypes it cannot model safely, especially intrinsics with `void*` or `void**` parameters used for circular addressing, because those have no corresponding LLVM intrinsic wrapper in this path.

## Important APIs and Data Structures

- `RustType` maps the C typedef vocabulary used by `hexagon_protos.h` into Rust ABI types. `Word32`, `UWord32`, `Byte`, and `Address` become `i32`; `Word64` and `UWord64` become `i64`; `Float32` and `Float64` become `f32` and `f64`; `void` becomes unit.
- `ImmediateInfo` records immediate-operand constraints detected from C parameter names. It stores signedness and bit width, later used to choose signed or unsigned const generic types and emit `static_assert_simm_bits!` or `static_assert_uimm_bits!`.
- `ArchGuard` tracks the currently active header guard while parsing. It distinguishes unguarded base intrinsics, `__HEXAGON_ARCH__ >= N`, and architecture-plus-audio guards. It also centralizes generated documentation text and generated `target_feature` attributes.
- `ScalarIntrinsic` is the parsed intermediate representation. It stores the public Q6 name, the builtin suffix, assembly syntax, instruction type, execution slots, return type, typed parameters, and architecture guard.
- `ScalarIntrinsic::llvm_link_name`, `rust_fn_name`, and `extern_fn_name` derive generated symbol names. LLVM links use `llvm.hexagon.<builtin with dots>`, public Rust wrappers preserve the original Q6 name, and private extern declarations are prefixed with `hexagon_`.
- `extract_instr_name` and `extract_leading_mnemonic` infer a test assertion mnemonic from assembly syntax for use with `assert_instr`.

## Control Flow

`main` prints a banner, resolves the crate directory from `CARGO_MANIFEST_DIR` or the current directory, reads `hexagon_protos.h`, parses intrinsics, chooses `../core_arch/src/hexagon/scalar.rs` as the output path, writes the generated file, and runs `rustfmt`.

Header parsing is line-oriented in `parse_header`. It precompiles regexes for architecture guards, Q6 macro definitions, C prototypes, C parameters, and immediate parameter names. While walking lines, it updates `current_guard` when it sees `#if __HEXAGON_ARCH__ >= ...`, resets it on most `#endif` lines, and looks for comment blocks containing `Assembly Syntax:`. For each such block, it scans metadata fields until the following `#define`, extracts the Q6 name and builtin suffix, parses the C prototype, and appends a `ScalarIntrinsic` if all types are supported.

Prototype parsing is handled by `parse_prototype`. It extracts the return type and parameter list, rejects unknown return types, splits parameters on commas, rejects any parameter type containing `void`, maps supported C types to `RustType`, detects immediates from the original parameter name, lowercases regular parameter names, and de-duplicates repeated names with numeric suffixes.

Generation happens in three stages. `generate_module_doc` emits the fixed module-level documentation and test import. `generate_extern_block` emits one unsafe `extern "unadjusted"` declaration per intrinsic with `#[link_name = "..."]`. `generate_functions` emits the public unsafe wrapper functions, including inline and target-feature attributes, unstable feature gates, optional legacy const-generic mapping for immediates, optional `assert_instr` attributes, static immediate bounds checks, and a call into the extern intrinsic declaration.

## Dependencies

This generator depends on the `regex` crate for all header matching. It uses only standard-library facilities otherwise: `HashMap` for parameter name de-duplication, file I/O through `std::fs` and `std::fs::File`, `std::io::Write` for output, `std::path::Path`, environment lookup, and `std::process::Command` to invoke `rustfmt`.

The input dependency is a checked-in `hexagon_protos.h` file in the generator crate directory. The generated Rust depends on APIs and macros expected to exist in `core_arch`, including `stdarch_test::assert_instr` under tests, `static_assert_simm_bits!`, `static_assert_uimm_bits!`, target-feature attributes, and the unstable `stdarch_hexagon` feature tracking issue.

## Integration Points

The primary integration point is the generated file `sources/rust/library/stdarch/crates/core_arch/src/hexagon/scalar.rs`. This file is expected to become part of the `core_arch` Hexagon module and expose Q6 scalar wrappers to users of stdarch.

LLVM integration is encoded through `#[link_name = "llvm.hexagon..."]` extern declarations. The generator assumes the `__builtin_HEXAGON_*` suffix in the header maps mechanically to an LLVM intrinsic name by replacing underscores with dots after the `llvm.hexagon.` prefix.

Rust compiler integration appears in generated attributes: `extern "unadjusted"` for the ABI surface, `#[target_feature]` for architecture-version requirements, `#[rustc_legacy_const_generics]` so immediate operands can be passed positionally, and `#[unstable(feature = "stdarch_hexagon", issue = "151523")]` for the public API gate.

Test integration is generated with `#[cfg_attr(test, assert_instr(...))]`. The mnemonic extraction is heuristic and is based on the assembly syntax string, so it ties header metadata directly to instruction-encoding tests.

## Risks

The parser is deliberately format-sensitive. It assumes metadata comment blocks precede a `#define`, fields are on single lines, prototypes match `(\w+) Q6_\w+\(([^)]*)\)`, and parameters split cleanly on commas. Header formatting changes could silently reduce coverage by causing intrinsics to be skipped.

Architecture guard tracking is simple and line-oriented. It resets on most `#endif` directives except include and HVX guards, so nested preprocessor structures that do not match the current assumptions could assign the wrong guard to later intrinsics.

Type mapping collapses unsigned integer typedefs to signed Rust integer types for the LLVM ABI. That matches many stdarch conventions, but it makes correctness dependent on the underlying intrinsic ABI and wrapper expectations.

Immediate detection is based on parameter names beginning with `I[usUS]\d+`. If LLVM or Qualcomm header naming changes, immediate operands may be emitted as ordinary runtime arguments or validated with the wrong signedness or bit width.

The generated `assert_instr` mnemonic comes from a heuristic over assembly syntax. Simple transfers, immediate loads, or nonstandard syntax can produce no assertion; ambiguous syntax can produce an assertion that is too broad or incorrect.

`generate_scalar_file` overwrites `scalar.rs` and then requires `rustfmt` to be available and successful. A rustfmt failure leaves a generated file on disk but reports an error from the generator.

## Test and Build Signals

The direct build signal is `cargo run` from `crates/stdarch-gen-hexagon-scalar`, which should read the header, report the byte count, report the number of parsed scalar intrinsics, write `core_arch/src/hexagon/scalar.rs`, and complete `rustfmt` successfully.

Useful correctness signals include the parsed intrinsic count staying near the documented scalar wrapper count, generated extern names matching LLVM intrinsic names, and generated public functions compiling under the `stdarch_hexagon` gate.

Generated test signals come from `assert_instr` attributes when `core_arch` tests are built. Immediate wrappers also rely on compile-time `static_assert_*_bits!` checks, so out-of-range const generic immediates should fail at compile time.
