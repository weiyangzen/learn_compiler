# Research: sources/rust/tests/assembly-llvm/riscv-redundant-memory-stores.rs

## Purpose

`sources/rust/tests/assembly-llvm/riscv-redundant-memory-stores.rs` is a Rust compiler assembly test that guards RISC-V and LoongArch lowering for integer max patterns, ensuring redundant memory traffic is avoided and target instructions are selected where available. It uses `emit-asm` output and the revisions `single implicit revision` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `with_mut_param`, `main`; types `SomeComplexType`. Relevant attributes and crate features include `#[no_mangle]`; feature gates are no unstable feature list beyond target/test defaults. The FileCheck surface is centered on labels `with_mut_param`; representative positive checks include `ld a2, 0(a1)`, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `-Copt-level=3 --target riscv64gc-unknown-linux-gnu`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `riscv`, and target availability gates `only-riscv64`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the RISC-V backend, Rust target ABI selection, target-feature propagation, and assembly checks for generated instruction sequences. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 33 source lines and 12 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
