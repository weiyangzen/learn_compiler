# Research: sources/rust/tests/assembly-llvm/riscv-float-struct-abi.rs

## Purpose

`sources/rust/tests/assembly-llvm/riscv-float-struct-abi.rs` is a Rust compiler assembly test that Validates RISC-V hard-float ABI handling for padded and packed float-containing structs through direct calls, returns, and tail calls. It uses `emit-asm` output and the revisions `single implicit revision` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `take_padded`, `get_padded`, `take_packed`, `get_packed`, `pass_padded`, `ret_padded`, `call_padded`, `receive_padded`, `pass_packed`, `ret_packed`, `call_packed`, `receive_packed`; types `Aligned`, `Padded`, `Packed`. Relevant attributes and crate features include `#[repr(C, align(64))]`, `#[repr(C)]`, `#[repr(C, packed)]`, `#[unsafe(no_mangle)]`; feature gates are no_core, lang_items. The FileCheck surface is centered on labels `pass_padded`, `ret_padded`, `pass_packed`, `ret_packed`; representative positive checks include `sb a1, 0(a0)`, `fld fa0, 64(a0)`, `addi sp, sp, -16`, `addi sp, sp, 16`, `ret`, `tail take_packed`, `addi sp, sp, -32`, `addi sp, sp, 32`, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `-Copt-level=3 --target riscv64gc-unknown-linux-gnu`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `riscv`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the RISC-V backend, Rust target ABI selection, target-feature propagation, and assembly checks for generated instruction sequences. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 177 source lines and 97 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
