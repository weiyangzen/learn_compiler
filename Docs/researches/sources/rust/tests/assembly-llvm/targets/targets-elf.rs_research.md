# Research: sources/rust/tests/assembly-llvm/targets/targets-elf.rs

## Purpose

`sources/rust/tests/assembly-llvm/targets/targets-elf.rs` is a Rust compiler assembly test that smoke-tests assembly emission for a large matrix of ELF targets and target-specific LLVM backend requirements. It uses `emit-asm` output and the revisions `aarch64_be_unknown_hermit, aarch64_be_unknown_linux_gnu, aarch64_be_unknown_linux_gnu_ilp32, aarch64_be_unknown_linux_musl, aarch64_be_unknown_netbsd, aarch64_be_unknown_none_softfloat, aarch64_kmc_solid_asp3, aarch64_linux_android, aarch64_nintendo_switch_freestanding, aarch64_unknown_freebsd, plus 250 more` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `test`. Relevant attributes and crate features include `#[no_mangle]`; feature gates are no_core, lang_items. The FileCheck surface is centered on labels none declared; representative positive checks include `.text`, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--target aarch64_be-unknown-hermit; --target aarch64_be-unknown-linux-gnu; --target aarch64_be-unknown-linux-gnu_ilp32; --target aarch64_be-unknown-linux-musl; --target aarch64_be-unknown-netbsd; --target aarch64_be-unknown-none-softfloat; plus 254 more revision-specific flag sets`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `aarch64, arm, hexagon, loongarch, m68k, mips, msp430, powerpc, riscv, sparc, systemz, webassembly, x86`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with Rust target specification coverage and LLVM backend availability for assembly smoke tests. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The revision matrix increases drift risk because each compile-flag combination can exercise a different ABI or target option path. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 830 source lines and 1 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
