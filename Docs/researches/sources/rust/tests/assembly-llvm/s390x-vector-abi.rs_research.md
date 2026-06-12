# Research: sources/rust/tests/assembly-llvm/s390x-vector-abi.rs

## Purpose

`sources/rust/tests/assembly-llvm/s390x-vector-abi.rs` is a Rust compiler assembly test that Validates s390x vector ABI behavior across z10/z13 CPUs and vector feature combinations for SIMD values and wrapper aggregates. It uses `emit-asm` output and the revisions `z10, z10_vector, z13, z13_no_vector` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `vector_ret_small`, `vector_ret`, `vector_ret_large`, `vector_wrapper_ret_small`, `vector_wrapper_ret`, `vector_wrapper_ret_large`, `vector_wrapper_padding_ret`, `vector_wrapper_with_zst_ret_small`, `vector_wrapper_with_zst_ret`, `vector_wrapper_with_zst_ret_large`, `vector_transparent_wrapper_ret_small`, `vector_transparent_wrapper_ret`, plus 14 more; types `i8x8`, `i8x16`, `i8x32`, `Wrapper`, `WrapperAlign16`, `WrapperWithZst`, `TransparentWrapper`. Relevant attributes and crate features include `#[repr(simd)]`, `#[repr(C)]`, `#[repr(C, align(16))]`, `#[repr(transparent)]`, `#[no_mangle]`; feature gates are no_core, lang_items, repr_simd. The FileCheck surface is centered on labels `vector_ret_small:`, `vector_ret:`, `vector_ret_large:`, `vector_wrapper_ret_small:`, `vector_wrapper_ret:`, `vector_wrapper_ret_large:`, `vector_wrapper_padding_ret:`, `vector_wrapper_with_zst_ret_small:`, `vector_wrapper_with_zst_ret:`, `vector_wrapper_with_zst_ret_large:`, plus 16 more; representative positive checks include `vlrepg %v24, 0(%r2)`, `vl %v24, 0(%r2), 3`, `mvc 0(8,%r2), 0(%r3)`, `mvc 0(16,%r2), 0(%r3)`, `vlgvg %r2, %v24, 0`, `lg %r2, 0(%r2)`, `.cfi_startproc`, while negative checks include `vlgvg`. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `-Copt-level=3 -Z merge-functions=disabled; --target s390x-unknown-linux-gnu  -C target-cpu=z10 --cfg no_vector; --target s390x-unknown-linux-gnu -C target-cpu=z10 -C target-feature=+vector; --target s390x-unknown-linux-gnu -C target-cpu=z13; --target s390x-unknown-linux-gnu -C target-cpu=z13 -C target-feature=-vector --cfg no_vector`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `systemz`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the SystemZ backend and Rust target options that affect s390x ABI, stack layout, or vector feature lowering. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The revision matrix increases drift risk because each compile-flag combination can exercise a different ABI or target option path. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 310 source lines and 71 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
