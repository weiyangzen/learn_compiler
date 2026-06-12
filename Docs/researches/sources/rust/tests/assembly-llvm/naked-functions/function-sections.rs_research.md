# Research: sources/rust/tests/assembly-llvm/naked-functions/function-sections.rs

## Purpose

`sources/rust/tests/assembly-llvm/naked-functions/function-sections.rs` is a Rust compiler assembly test that Validates that naked functions and ordinary functions are emitted into the expected text sections when `-Zfunction-sections` is toggled across Linux x86_64 and Apple aarch64 revisions. It uses `emit-asm` output and the revisions `linux-x86-gnu-fs-true, linux-x86-gnu-fs-false, macos-aarch64-fs-true, macos-aarch64-fs-false, windows-x86-gnu-fs-true, windows-x86-gnu-fs-false, windows-x86-msvc-fs-true, windows-x86-msvc-fs-false, x86-uefi-fs-true, x86-uefi-fs-false` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `naked_ret`, `omarker`, `regular_ret`. Relevant attributes and crate features include `#[unsafe(naked)]`, `#[unsafe(no_mangle)]`; feature gates are no_core. The FileCheck surface is centered on labels `naked_ret:`, `omarker:`, `regular_ret:`; representative positive checks include none declared, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `--target x86_64-unknown-linux-gnu -Zfunction-sections=true; --target x86_64-unknown-linux-gnu -Zfunction-sections=false; --target aarch64-apple-darwin -Zfunction-sections=true; --target aarch64-apple-darwin -Zfunction-sections=false; --target x86_64-pc-windows-gnu -Zfunction-sections=true; --target x86_64-pc-windows-gnu -Zfunction-sections=false; plus 4 more revision-specific flag sets`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal:  Inline assembly is part of the test body, so the emitted text is intentionally close to the source-level asm template. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `aarch64, x86`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the Rust naked-function lowering path, inline assembly validation, per-target symbol emission, and compiletest assembly comparison. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The revision matrix increases drift risk because each compile-flag combination can exercise a different ABI or target option path. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 97 source lines and 3 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
