# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/sve2/aarch64.spec.yml

## Purpose

`aarch64.spec.yml` is the AArch64 SVE2 intrinsic specification consumed by `stdarch-gen-arm`. It declares the target architecture, base target features, LLVM intrinsic namespace, global generation switches, and 192 SVE2 intrinsic families. The file is declarative input: each item describes generated Rust intrinsic names, argument and return templates, type matrices, immediate constraints, predication behavior, scalar `_n` variants, target-feature refinements, documentation text, expected instruction assertions, and LLVM or Rust wrapper composition.

The top-level settings target `aarch64`, require both `sve` and `sve2`, use `llvm.aarch64.sve` as the LLVM prefix, enable automatic LLVM signedness conversion, and request generated load/store tests.

## Important APIs/Data Structures

- `arch_cfgs` provides the global `ArchitectureSettings` consumed by the generator: `arch_name`, `target_feature`, and `llvm_prefix`.
- YAML anchors define reusable generated attributes. `sve-unstable` expands to the unstable feature gate for `stdarch_aarch64_sve`, while `msvc-disabled` supports conditional assertion attributes for codegen cases disabled under MSVC.
- Each `intrinsics` entry maps to the generator's `Intrinsic` schema. Important fields include `name`, `attr`, `doc`, `arguments`, `return_type`, `types`, `static_defs`, `constraints`, `target_features`, `zeroing_method`, `n_variant_op`, `assert_instr`, `safety`, and `compose`.
- Type placeholders such as `{type}`, `{type[0]}`, `{sve_type}`, `{predicate}`, `{size}`, `{size_literal}`, and `{type_kind.su}` bind entries to concrete scalar, vector, predicate, and instruction spellings.
- `compose` primarily uses `LLVMLink` entries, but some intrinsics call generated Rust wrappers or `crate::intrinsics::transmute_unchecked`.
- The spec covers bit permutation, histogram/match, halving and saturating arithmetic, complex arithmetic, widening/narrowing add/sub, while predicates, table lookup, conversions, non-temporal load/store and gather/scatter, absolute difference/accumulate, boolean ternary ops, SHA3/AES/SM4 feature families, shifts, pairwise reductions, lane multiply/accumulate, polynomial multiply, and SVE2-specific crypto operations.

## Control Flow

The generator reads the global context first, then iterates each intrinsic entry. For each entry it expands `types` into input sets, combines them with predication forms inferred from name wildcards such as `{_mxz}`, creates optional `_n` variants from `n_variant_op`, builds signatures and substitutions, validates const-generic constraints, emits assertions before the body, and builds the `compose` expression list.

Most entries lower directly to one LLVM intrinsic by name, for example `LLVMLink: { name: "bext.x.{sve_type}" }`. Entries with immediates add `static_defs`, constraint assertions, and explicit `FnCall` nodes passing the immediate values. Predicated entries with `zeroing_method` rely on generator pass-through logic to synthesize `_x` or `_z` forms from a merging form. Wrapper entries, such as polynomial multiply forms that transmute pair results, route through existing generated functions instead of declaring a separate LLVM link.

## Dependencies

This file depends on the `stdarch-gen-arm` YAML schema implemented by the Rust files in the same crate. It relies on wildcard expansion, type representation conversion, predicate-form generation, constraint handling, LLVM link generation, instruction assertion serialization, and automatic signedness conversion.

Generated code depends on LLVM AArch64 SVE/SVE2 intrinsic names, Rust architecture vector and predicate types, target features including `sve2-bitperm`, `sve2-aes`, `sve2-sha3`, and `sve2-sm4`, and internal Rust intrinsic helpers for transmutation or wrapper calls. Memory entries also depend on pointer safety annotations and generated load/store tests.

## Integration Points

The direct integration point is the generator's `GeneratorInput`, where this file supplies the global context and the `intrinsics` list. Generated APIs integrate into Rust `stdarch` as unstable AArch64 SVE/SVE2 intrinsics and into LLVM through generated `unsafe extern "unadjusted"` declarations.

`assert_instr` integrates with codegen tests by checking emitted assembly mnemonics and, for immediate forms, argument conditions such as `IMM_INDEX = 0` or `IMM_ROTATION = 90`. The top-level `generate_load_store_tests: true` connects the non-temporal load/store and gather/scatter entries to generated memory-oriented test coverage.

## Risks

Template errors can fan out widely because a single entry expands across many type, predication, and `_n` variants. The most sensitive fields are `types`, `arguments`, `return_type`, `compose`, `constraints`, and `n_variant_op`.

Immediate constraints must match architecture and LLVM requirements exactly. Wrong ranges for shifts, rotations, or lane indices can either reject valid APIs or generate invalid LLVM calls. Memory entries carry additional risk around pointer provenance, index-vs-offset scaling, signed and unsigned extending loads, and store safety text. Feature-gated crypto and bit-permutation families must keep target features aligned with the instructions they expose.

## Test/Build Signals

Good signals are successful YAML deserialization, full generator expansion, Rust compilation of generated stdarch code, and passing generated `assert_instr` codegen checks. Load/store-specific generated tests are expected because the file enables `generate_load_store_tests`. This research did not run a generator or compiler; inspection was limited to the listed source file and generator-facing structure.
