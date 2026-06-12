# Research: sources/rust/library/stdarch/crates/stdarch-gen-loongarch/src/main.rs

## Purpose

This file is the command-line generator for LoongArch LSX/LASX stdarch artifacts. It can turn vendor header declarations into `.spec` metadata, turn `.spec` metadata into Rust intrinsic bindings under `core_arch/src/loongarch64/<ext>/generated.rs`, and generate a C program that emits Rust test cases comparing Rust intrinsic behavior against C compiler intrinsics.

## Important APIs/Data Structures

- `Lines` is a small display helper for generated complete lines, currently used to format generated attributes with newline-prefixed output.
- `TargetFeature` models `Lsx` and `Lasx`, maps input extension names, emits `#[target_feature(enable = "...")]`, selects vector width in bytes, and adds `frecipe` for selected reciprocal-estimate intrinsics.
- `portable_intrinsics()` loads `portable-intrinsics.txt` as a `HashSet<&'static str>` and marks matching generated spec entries as `impl = portable`.
- `gen_spec`, `gen_bind`, and `gen_test` are the three top-level generation modes.
- `gen_bind_body` maps LoongArch spec data types such as `V16QI`, `CVPOINTER`, `SI`, `UQI`, and `V4DF` into Rust internal vector ABI types and public intrinsic types.
- `gen_test_body` maps the same data type vocabulary into C unions/scalars and generated Rust test snippets.

## Control Flow

`main()` reads the first CLI argument as the input path, classifies the extension as `lasx` when the filename starts with `lasx`, otherwise `lsx`, then dispatches by input shape: header files call `gen_spec`, non-header inputs with a second argument call `gen_test`, and other non-header inputs call `gen_bind`.

`gen_spec()` reads a header line-by-line, tracks the most recent `Assembly instruction format` and `Data types in instruction templates` comments, and emits one spec stanza per discovered `__<ext>_...` function. `gen_bind()` reads those spec stanzas, skips entries marked `impl = portable`, accumulates extern declarations, and appends public Rust wrappers from `gen_bind_body()`. `gen_test()` reads spec stanzas, emits C unions and helper functions, and generates a C `main` that prints Rust `#[simd_test]` functions.

## Dependencies

The file uses only the Rust standard library plus the local `portable-intrinsics.txt` include. Generated Rust assumes `crate::mem::transmute`, LoongArch SIMD type aliases, `static_assert_simm_bits!`, `static_assert_uimm_bits!`, `#[unstable(feature = "stdarch_loongarch")]`, and LLVM intrinsic link names like `llvm.loongarch.<name>`. Generated C assumes LSX/LASX compiler headers (`lsxintrin.h`, `lasxintrin.h`) and standard C integer/stdio headers.

## Integration Points

The generated binding target is `crates/core_arch/src/loongarch64/<ext>/generated.rs`, defaulting `OUT_DIR` to `crates/core_arch` when absent. Header-to-spec and test-generation modes write `<ext>.spec` or `<ext>.c` into `OUT_DIR`. The command examples embedded in generated output document the expected cargo invocations from the stdarch workspace.

## Risks

The parser is intentionally simple and depends on exact header comment text, function naming, comma-separated type metadata, and assembly-format positions. Unsupported type names, argument counts beyond four, and unrecognized immediate formats panic. Pointer mutability is inferred from store-like names containing `vst`, which is convenient but name-sensitive. The generated tests use random values, making failures potentially harder to reproduce unless the emitted test source is preserved.

## Test/Build Signals

Successful generation requires the input header/spec to match the supported LoongArch type and operand vocabulary. Binding output should compile as part of `core_arch` for `loongarch64` with LSX/LASX target features, and generated tests should compile through the emitted C program and then as Rust `stdarch_test::simd_test` tests. Build failures around `rustc_legacy_const_generics`, immediate static assertions, or `llvm.loongarch.*` link names are strong signals that spec metadata and wrapper generation diverged.
