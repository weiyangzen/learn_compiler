# Research: sources/rust/tests/assembly-llvm/s390x-softfloat-abi.rs

## Purpose

`sources/rust/tests/assembly-llvm/s390x-softfloat-abi.rs` is a Rust compiler assembly test that Validates s390x soft-float ABI lowering for floating scalar arguments and returns without vector/floating register ABI assumptions. It uses `emit-asm` output and the revisions `enable-softfloat, disable-softfloat` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `extern_func`, `test_softfloat`; types `a`, `the`. Relevant attributes and crate features include `#[no_mangle]`; feature gates are no_core, lang_items. The FileCheck surface is centered on labels `test_softfloat`; representative positive checks include none declared, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `-Copt-level=3 --crate-type=lib; --target=s390x-unknown-none-softfloat; --target=s390x-unknown-linux-gnu`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `systemz`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `ignore-backends: gcc`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the SystemZ backend and Rust target options that affect s390x ABI, stack layout, or vector feature lowering. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The revision matrix increases drift risk because each compile-flag combination can exercise a different ABI or target option path. Missing LLVM backend components will skip or fail the test before codegen behavior is observed. The explicit ignore gates document known unsupported or policy-different targets; removing them can create noisy cross-target failures. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 64 source lines and 1 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
