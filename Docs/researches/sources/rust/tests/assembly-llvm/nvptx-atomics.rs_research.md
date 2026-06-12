# Research: sources/rust/tests/assembly-llvm/nvptx-atomics.rs

## Purpose

`sources/rust/tests/assembly-llvm/nvptx-atomics.rs` is a Rust compiler assembly test that verifies NVPTX code generation for Rust atomic operations maps to global PTX atomic instructions with expected width and signedness. It uses `ptx-linker` output and the revisions `single implicit revision` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `atomics_kernel`. Relevant attributes and crate features include `#[no_mangle]`; feature gates are abi_ptx, core_intrinsics. The FileCheck surface is centered on labels none declared; representative positive checks include `atom.global.and.b32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.cas.b32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1, 2;`, `atom.global.max.s32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.min.s32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.or.b32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.max.u32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.min.u32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.add.u32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.exch.b32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, `atom.global.xor.b32 %{{r[0-9]+}}, [%{{rd[0-9]+}}], 1;`, plus 5 more, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--crate-type cdylib`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `no explicit LLVM component gate`, and target availability gates `only-nvptx64`. Ignored or unsupported configurations are recorded as `ignore-nvptx64`. Auxiliary crates are `breakpoint-panic-handler.rs`. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the NVPTX backend, PTX linker mode, CUDA-style kernel/function ABI contracts, and compiletest FileCheck validation of PTX text. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The explicit ignore gates document known unsupported or policy-different targets; removing them can create noisy cross-target failures. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 86 source lines and 26 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
