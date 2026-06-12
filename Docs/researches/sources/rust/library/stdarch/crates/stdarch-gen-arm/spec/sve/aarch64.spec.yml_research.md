# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/sve/aarch64.spec.yml

## Purpose

This YAML file is the AArch64 SVE intrinsic specification consumed by the `stdarch-gen-arm` generator. It declares that generated APIs target `arch_name: aarch64`, require the `sve` target feature, and map generated LLVM intrinsic references under the `llvm.aarch64.sve` prefix. The file is data rather than executable code: each `intrinsics` item describes one public Rust intrinsic family, its type expansion, const-generic immediate operands, LLVM lowering, wrapper composition, documentation string, and assembly test expectation.

The top-level switches also shape generation globally: `uses_neon_types: true` allows reuse of NEON vector-related type machinery, `auto_llvm_sign_conversion: true` lets the generator derive signed/unsigned LLVM spellings from type metadata, and `generate_load_store_tests: true` asks the generator to emit load/store-focused tests for the memory intrinsic families.

## Important APIs/Data Structures

The central data structure is the `intrinsics` array. Each entry describes a generated Rust API family using fields such as:

- `name`: templated Rust intrinsic name. Bracketed and braced fragments such as `[{_n}_{type}]`, `{_mxz}`, `{size_literal[1]}`, and `{index_or_offset}` expand across type, predication, scalar, and naming variants.
- `attr`: usually the YAML anchor `*sve-unstable`, which expands to a `FnCall` attribute marking generated APIs as `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`.
- `doc`: short generated documentation text.
- `arguments` and `return_type`: Rust-level signature templates using placeholders such as `{predicate}`, `{sve_type}`, `{sve_type[0]}`, `*const {type}`, and tuple-like SVE vector types.
- `types`: scalar or tuple type matrix driving expansion over floats, signed integers, unsigned integers, predicates, and mixed-width conversions.
- `static_defs`: const-generic or type-parameter declarations, commonly `const IMM_INDEX: i32`, `const IMM_ROTATION: i32`, `const PATTERN: svpattern`, `const OP: svprfop`, or `T`.
- `constraints`: validation rules for immediate operands and generic choices, including fixed value sets, numeric ranges, `vec_max_elems_type`, `sve_max_elems_type`, and type-size-sensitive ranges.
- `substitutions`: local derived names or fragments, for example sign/zero extension wording, prefetch index/offset suffixes, and conversion suffixes.
- `zeroing_method`: policy for `_m`, `_x`, and `_z` predicated variants, typically selecting an existing operand as inactive lanes or dropping an explicit `inactive` argument.
- `n_variant_op`: the operand used for scalar `_n` variants.
- `assert_instr`: expected instruction mnemonic or mnemonic plus condition for generated codegen tests.
- `compose`: lowering recipe, usually `LLVMLink` to a named LLVM intrinsic followed by optional `FnCall` wrapper composition.

Important intrinsic families covered by the file include arithmetic (`svadd`, `svsub`, `svmul`, `svdiv`, saturating add/sub), comparisons (`svcmp*`, absolute comparisons, unordered floating compare), vector construction and tuple operations (`svdup*`, `svcreate*`, `svget*`, `svset*`, `svundef*`), permutation (`svzip*`, `svuzp*`, `svtrn*`, `svrev*`, `svtbl`), loads/stores and gather/scatter variants, first-fault register operations (`svrdffr`, `svsetffr`, `svwrffr`), predicate operations (`svptrue`, `svpfalse`, `svptest*`, `svbrk*`, `svsel`), reductions (`svaddv`, `svmaxv`, `svminv`, logical reductions), conversions and reinterpretation, prefetch, dot product, and matrix multiply-accumulate families gated by features such as `i8mm`, `f32mm`, and `f64mm`.

## Control Flow

The generator's effective control flow is declarative:

1. Read top-level architecture configuration and global generation flags.
2. Expand the `sve-unstable` YAML anchor into generated function attributes.
3. Iterate each `intrinsics` entry.
4. Expand `name`, `arguments`, `return_type`, `types`, and local `substitutions` into concrete Rust functions for each type and naming variant.
5. Apply `static_defs` and `constraints` to generate const-generic signatures and compile-time validation for immediates, lane indices, patterns, and prefetch operations.
6. Use `zeroing_method` and `n_variant_op` to synthesize predicated `_m/_x/_z` and scalar `_n` forms where requested.
7. Emit the requested lowering from `compose`: either link to an LLVM SVE intrinsic through `LLVMLink`, call another generated intrinsic through `FnCall`, or call internal Rust SIMD helpers such as scalable tuple creation/access, `simd_select`, or `transmute_unchecked`.
8. Generate codegen checks from `assert_instr`, including conditional checks for immediate values such as rotation or lane index.

Many entries avoid direct LLVM declarations by composing existing generated functions. Examples include less-than comparisons implemented by swapping operands into greater-than forms, default pattern helpers calling `_pat` variants with `SV_ALL`, signed-unsigned dot product wrappers that reorder operands into an unsigned-signed intrinsic, and `_vnum` memory operations that adjust addressing through a lower-level intrinsic.

## Dependencies

This spec depends on the generator's YAML schema and placeholder vocabulary. Placeholders such as `{type}`, `{type_kind.fsu}`, `{sve_type}`, `{predicate}`, `{size}`, `{size_literal}`, `{_mxz}`, and `{index_or_offset}` must be understood by `stdarch-gen-arm` for expansion to succeed.

Generated APIs depend on Rust SIMD and architecture support exposed elsewhere in the standard library build. The file references:

- LLVM AArch64 SVE intrinsic names under `llvm.aarch64.sve`, including arithmetic, compare, load/store, predicate, prefetch, dot product, and matrix multiply operations.
- Rust architecture types such as SVE vector types, predicate types, `svpattern`, and `svprfop`.
- Internal intrinsic helpers including `crate::intrinsics::simd::scalable::sve_tuple_create2`, `sve_tuple_create3`, `sve_tuple_create4`, `sve_tuple_get`, `sve_tuple_set`, `simd_select`, and `crate::intrinsics::transmute_unchecked`.
- Target features beyond base SVE for some families, notably `i8mm`, `f32mm`, and `f64mm`.

The file also relies on LLVM accepting exact intrinsic spellings generated by `LLVMLink`. A few names encode suffixes directly, such as `.x`, `.z`, `.wide`, `.lane`, `.sret`, and predicate-width names like `nxv16i1`.

## Integration Points

The direct integration point is the `stdarch-gen-arm` code generator, which turns this YAML into Rust `stdarch` source and test artifacts for `aarch64` SVE intrinsics. Generated functions are integrated into the Rust standard architecture intrinsic surface under an unstable feature gate, so downstream Rust code can access them only with the matching unstable feature and target configuration.

The generated code integrates with LLVM through declarations or calls to AArch64 SVE intrinsics. The `assert_instr` fields integrate with codegen tests by checking that generated Rust functions lower to expected assembly mnemonics. The `generate_load_store_tests` flag specifically ties the extensive `svld*`, `svst*`, gather, scatter, first-fault, non-temporal, replicate, and tuple memory families into generated load/store test coverage.

The spec also integrates with existing generated APIs internally. Several entries are wrapper aliases or transformed calls into earlier entries, so changes to a base intrinsic can affect derived forms. Predicate helpers, comparison inversions, `svlen`, `svmov_b_z`, reinterpretation, tuple create/get/set, and signed/unsigned dot-product variants are examples of this intra-spec coupling.

## Risks

The highest risk is silent misgeneration from a wrong template, placeholder, or LLVM intrinsic spelling. Because one YAML entry can expand into many functions across types and predication modes, a small mistake in `types`, `n_variant_op`, `zeroing_method`, or `compose` can affect a broad public API surface.

Immediate constraints are another sensitive area. Lane indices, rotations, pattern factors, prefetch operations, and shift counts must match hardware and LLVM requirements exactly. Too-permissive constraints can generate invalid LLVM calls; too-strict constraints can reject valid architecture forms.

Memory intrinsic entries are dense and repetitive, especially gather/scatter, sign/zero extending loads, first-fault loads, non-temporal accesses, tuple loads/stores, and `_vnum` variants. Their risks include pointer type mismatches, index-vs-offset confusion, signedness mistakes, incorrect element scaling, or calling a wrapper with operands in the wrong order.

Feature gating must remain precise. Intrinsics using `i8mm`, `f32mm`, or `f64mm` need correct target-feature metadata in addition to the top-level SVE requirement. Missing or excessive gating would either expose unsupported instructions or make valid APIs unavailable.

Wrapper composition creates dependency risks inside the same spec. If a base function name changes or an operand order is altered, wrapper entries that call it can still parse but generate semantically wrong code.

## Test/Build Signals

Useful validation signals for this file are generator success, Rust build success for generated `stdarch` sources, and generated codegen tests matching every `assert_instr` expectation. Since `assert_instr` is present throughout the file, assembly-level checks should catch many wrong LLVM links, missing instruction selections, and immediate-dependent variants.

The top-level `generate_load_store_tests: true` is an explicit signal that load/store families should produce additional generated tests. Given the size of the memory section, successful generation and passing load/store codegen tests are important confidence indicators.

No command was run to regenerate or compile the project for this report. The local research inspection confirmed the source file has 5,201 lines and is a single large declarative YAML spec centered on AArch64 SVE intrinsic generation.
