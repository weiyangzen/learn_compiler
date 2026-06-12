# Research: sources/rust/library/stdarch/crates/stdarch-gen-hexagon/src/main.rs

## Purpose
This file is the standalone Hexagon HVX intrinsic generator for `stdarch`. It reads the checked-in LLVM `hvx_hexagon_protos.h` header, extracts Q6 intrinsic metadata, and emits two Rust modules: 64-byte HVX mode `v64.rs` and 128-byte HVX mode `v128.rs`.

## Important APIs/Data Structures
- `VectorMode` distinguishes `V64` and `V128` output and supplies byte width, bit width, lane count, and target feature names.
- `IntrinsicInfo` is the central parsed record: Q6 wrapper name, LLVM builtin name, instruction name, assembly syntax, instruction type, execution slots, minimum HVX architecture, return type, parameters, and optional compound expression.
- `RustType` maps the supported C header types (`HVX_Vector`, `HVX_VectorPair`, `HVX_VectorPred`, `Word32`, `HVX_Vector*`, `void`) into generated Rust signatures and extern declarations.
- `CompoundExpr` models parsed macro bodies as builtin calls, parameter references, or integer literals.
- `BuiltinSignature`, `get_compound_helper_signatures`, and `get_compound_overrides` cover helper builtins that compound Q6 macros use but simple Q6 wrappers do not necessarily declare directly.
- `get_simd_intrinsic_mappings` replaces a small set of HVX bitwise and word arithmetic wrappers with generic `simd_*` intrinsics when the semantics match.

## Control Flow
`main` resolves `CARGO_MANIFEST_DIR`, reads `hvx_hexagon_protos.h`, parses all header entries, filters out intrinsics whose minimum architecture exceeds `MAX_SUPPORTED_ARCH`, prints summary counts, and generates both output modules. `parse_header` walks the header line by line, tracks `#if __HVX_ARCH__ >= N`, captures comment metadata, finds the following `#define`, parses the C prototype, and classifies the macro as simple or compound based on builtin call count. Simple intrinsics become direct extern calls or generic SIMD calls. Compound intrinsics are parsed into `CompoundExpr`, emitted as nested helper calls, and sometimes overridden to insert explicit `HvxVector`/`HvxVectorPred` transmutes.

For each vector mode, `generate_module_file` concatenates module documentation, generated `types!` definitions, an `unsafe extern "unadjusted"` block, and public unsafe wrapper functions, then runs `rustfmt` on the generated file.

## Dependencies
- External crate: `regex` for prototype, macro, and architecture parsing.
- Standard library APIs: `HashMap`, `HashSet`, filesystem reads/writes, `Path`, `Command`.
- Local input file: `hvx_hexagon_protos.h` in the generator crate directory.
- Generated Rust depends on `stdarch_test::assert_instr`, `crate::intrinsics::simd::{simd_add, simd_and, simd_or, simd_sub, simd_xor}`, the `types!` macro, LLVM Hexagon intrinsic link names, and the unstable `stdarch_hexagon` feature.
- Tool dependency: `rustfmt` must be available when the generator runs.

## Integration Points
The generator writes to `../core_arch/src/hexagon/v64.rs` and `../core_arch/src/hexagon/v128.rs` relative to the crate directory. It encodes the public Hexagon HVX API names directly from Q6 header names, preserves architecture feature requirements through `target_feature(enable = "hvxv...")`, and uses `.128B` LLVM link-name suffixes for 128-byte mode builtins. The generated modules are expected to integrate with Rust core architecture intrinsics and downstream instruction assertion tests.

## Risks
- Header parsing is regex- and line-structure-sensitive; changes in LLVM comment/prototype/macro formatting can drop intrinsics or misclassify compound macros.
- `RustType::from_c_type` supports only a narrow set of C types, so new header types are skipped by parse failure.
- Compound generation depends on a manually maintained helper signature table; missing signatures only warn and can leave generated wrappers incomplete.
- Predicate/vector representation conversions rely on `core::mem::transmute`, so signature mistakes can become unsound generated code.
- `current_arch` only updates when seeing matching `#if` lines and does not model all possible preprocessor nesting.
- Running the generator mutates generated stdarch source files and requires `rustfmt`, so generation can fail in minimal environments.

## Test/Build Signals
Useful signals are the generator's printed counts for parsed, filtered, simple, compound, and per-architecture intrinsics. Successful completion also requires both output files to be created and `rustfmt` to exit successfully. Downstream compile checks for the Hexagon target and `stdarch_test` `assert_instr` checks are the meaningful validation that link names, signatures, target features, and generated instruction names still match LLVM/rustc expectations.
