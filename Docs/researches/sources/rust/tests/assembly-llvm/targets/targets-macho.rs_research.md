# Research: sources/rust/tests/assembly-llvm/targets/targets-macho.rs

## Purpose

`sources/rust/tests/assembly-llvm/targets/targets-macho.rs` is a Rust compiler assembly test that smoke-tests assembly emission for Mach-O Apple targets and their text-section spelling. It uses `emit-asm` output and the revisions `aarch64_apple_darwin, aarch64_apple_ios, aarch64_apple_ios_macabi, aarch64_apple_ios_sim, aarch64_apple_tvos, aarch64_apple_tvos_sim, arm64e_apple_tvos, aarch64_apple_watchos, aarch64_apple_watchos_sim, arm64_32_apple_watchos, plus 14 more` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `test`. Relevant attributes and crate features include `#[no_mangle]`; feature gates are no_core, lang_items. The FileCheck surface is centered on labels none declared; representative positive checks include `.section __TEXT,__text`, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--target aarch64-apple-darwin; --target aarch64-apple-ios; --target aarch64-apple-ios-macabi; --target aarch64-apple-ios-sim; --target aarch64-apple-tvos; --target aarch64-apple-tvos-sim; plus 18 more revision-specific flag sets`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `aarch64, arm, x86`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with Rust target specification coverage and LLVM backend availability for assembly smoke tests. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The revision matrix increases drift risk because each compile-flag combination can exercise a different ABI or target option path. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 93 source lines and 1 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
