# Research: sources/rust/tests/assembly-llvm/sparc-struct-abi.rs

## Purpose

`sources/rust/tests/assembly-llvm/sparc-struct-abi.rs` is a Rust compiler assembly test that probes SPARC struct ABI handling for small and larger aggregates through no-op read/write functions. It uses `emit-asm` output and the revisions `single implicit revision` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `callee`, `opaque_callee`, `tst_use`, `clobber`, `tail_call_avoidance_fn`, `caller`, `misaligned_arg`, `misaligned_ret`, `floats_arg`, `floats_ret`, `less_floats_arg`, `less_floats_ret`, plus 7 more; types `Franta`, `Misaligned`, `AlignToMakeAssemblyShorter`, `Floats`, `LessFloats`, `NotMisaligned`, `Align16`, `where`, `I32F32Input`, `I32F32Output`, `C`. Relevant attributes and crate features include `#[repr(C)]`, `#[repr(C, packed)]`, `#[repr(C, align(16))]`, `#[unsafe(no_mangle)]`; feature gates are no_core, lang_items; f128. The FileCheck surface is centered on labels `callee:`, `caller:`, `misaligned_arg:`, `misaligned_ret:`, `floats_arg:`, `floats_ret:`, `less_floats_arg:`, `less_floats_ret:`, `not_misaligned_arg:`, `not_misaligned_ret:`, plus 4 more; representative positive checks include `st %f3, [[PLACE_D:.*]]`, `st %f2, [[PLACE_C:.*]]`, `st %f1, [[PLACE_B:.*]]`, `st %f0, [[PLACE_A:.*]]`, `call tst_use`, `ld [{{.*}}], %f0`, `ld [{{.*}}], %f1`, `ld [{{.*}}], %f2`, `ld [{{.*}}], %f3`, `call opaque_callee`, plus 13 more, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--target=sparcv9-sun-solaris -Copt-level=3`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `sparc`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with Rust compiler codegen, LLVM target lowering, and compiletest assembly-output validation. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 255 source lines and 85 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
