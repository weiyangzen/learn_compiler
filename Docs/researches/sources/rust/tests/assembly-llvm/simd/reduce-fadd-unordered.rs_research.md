# Research: sources/rust/tests/assembly-llvm/simd/reduce-fadd-unordered.rs

## Purpose

`sources/rust/tests/assembly-llvm/simd/reduce-fadd-unordered.rs` is a Rust compiler assembly test that checks unordered floating-point SIMD reduction lowering, primarily ensuring the intended vector reduction path appears in assembly. It uses `emit-asm` output and the revisions `x86_64, aarch64` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `reduce_fadd_negative_zero`. Relevant attributes and crate features include none declared; feature gates are portable_simd; core_intrinsics. The FileCheck surface is centered on labels `reduce_fadd_negative_zero`; representative positive checks include `ret`, while negative checks include `{{f?}}add{{p?s*}}`. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--crate-type=lib -Copt-level=3; -Ctarget-feature=+sse3`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `no explicit LLVM component gate`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `ignore-sgx Test incompatible with LVI mitigations`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with Rust SIMD intrinsics, `repr(simd)` ABI lowering, target-feature-specific LLVM instruction selection, and assembly FileCheck tests. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The revision matrix increases drift risk because each compile-flag combination can exercise a different ABI or target option path. The explicit ignore gates document known unsupported or policy-different targets; removing them can create noisy cross-target failures. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 32 source lines and 3 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
