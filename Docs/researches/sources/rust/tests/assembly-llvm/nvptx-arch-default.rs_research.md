# Research: sources/rust/tests/assembly-llvm/nvptx-arch-default.rs

## Purpose

`sources/rust/tests/assembly-llvm/nvptx-arch-default.rs` is a Rust compiler assembly test that records the default NVPTX PTX version, target architecture, and 64-bit address-size metadata emitted through the PTX linker path. It uses `ptx-linker` output and the revisions `single implicit revision` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are the file is mostly directive-driven and contains minimal or empty Rust items. Relevant attributes and crate features include none declared; feature gates are no unstable feature list beyond target/test defaults. The FileCheck surface is centered on labels none declared; representative positive checks include `.version 7.0`, `.target sm_70`, `.address_size 64`, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--crate-type cdylib`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The source intentionally relies on crate-level directives and backend defaults rather than substantial Rust control flow. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `no explicit LLVM component gate`, and target availability gates `only-nvptx64`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are `breakpoint-panic-handler.rs`. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the NVPTX backend, PTX linker mode, CUDA-style kernel/function ABI contracts, and compiletest FileCheck validation of PTX text. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 13 source lines and 3 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
