# Research: sources/rust/tests/assembly-llvm/nvptx-kernel-abi/nvptx-kernel-args-abi-v7.rs

## Purpose

`sources/rust/tests/assembly-llvm/nvptx-kernel-abi/nvptx-kernel-args-abi-v7.rs` is a Rust compiler assembly test that documents NVPTX PTX ISA 7 kernel `.entry` parameter ABI for scalars and aggregates. It uses `ptx-linker` output and the revisions `single implicit revision` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `f_u8_arg`, `f_u16_arg`, `f_u32_arg`, `f_u64_arg`, `f_u128_arg`, `f_i8_arg`, `f_i16_arg`, `f_i32_arg`, `f_i64_arg`, `f_i128_arg`, `f_f32_arg`, `f_f64_arg`, plus 16 more; types `SingleU8`, `DoubleU8`, `TripleU8`, `TripleU16`, `DoubleI32`, `TripleU32`, `TripleU64`, `DoubleFloat`, `TripleFloat`, `TripleDouble`, `ManyIntegers`, `ManyNumerics`. Relevant attributes and crate features include `#[repr(C)]`, `#[no_mangle]`; feature gates are abi_ptx, lang_items, no_core. The FileCheck surface is centered on labels none declared; representative positive checks include `.version 7`, `.visible .entry f_u8_arg(`, `.param .u8 f_u8_arg_param_0`, `.visible .entry f_u16_arg(`, `.param .u16 f_u16_arg_param_0`, `.visible .entry f_u32_arg(`, `.param .u32 f_u32_arg_param_0`, `.visible .entry f_u64_arg(`, `.param .u64 f_u64_arg_param_0`, `.visible .entry f_u128_arg(`, plus 47 more, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--crate-type cdylib -C target-cpu=sm_86`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `no explicit LLVM component gate`, and target availability gates `only-nvptx64`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the NVPTX backend, PTX linker mode, CUDA-style kernel/function ABI contracts, and compiletest FileCheck validation of PTX text. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 251 source lines and 57 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
