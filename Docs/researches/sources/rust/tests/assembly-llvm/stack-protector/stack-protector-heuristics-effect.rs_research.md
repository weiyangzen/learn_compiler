# Research: sources/rust/tests/assembly-llvm/stack-protector/stack-protector-heuristics-effect.rs

## Purpose

`sources/rust/tests/assembly-llvm/stack-protector/stack-protector-heuristics-effect.rs` is a Rust compiler assembly test that covers non-Windows stack-protector heuristics for arrays, address-taken locals, alloca, and large local values under multiple protection modes. It uses `emit-asm` output and the revisions `all, strong, basic, none, missing` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `emptyfn`, `array_char`, `array_u8_1`, `array_u8_small`, `array_u8_large`, `array_bytesizednewtype_9`, `local_var_addr_used_indirectly`, `local_string_addr_taken`, `f`, `local_var_addr_taken_used_locally_only`, `local_large_var_moved`, `local_large_var_cloned`, plus 5 more; types `ByteSizedNewtype`, `Gigastruct`, `size`. Relevant attributes and crate features include `#[no_mangle]`; feature gates are unsized_fn_params. The FileCheck surface is centered on labels `emptyfn{{:|\[}}`, `array_char{{:|\[}}`, `array_u8_1{{:|\[}}`, `array_u8_small{{:|\[}}`, `array_u8_large{{:|\[}}`, `array_bytesizednewtype_9{{:|\[}}`, `local_var_addr_used_indirectly{{:|\[}}`, `local_string_addr_taken{{:|\[}}`, `local_var_addr_taken_used_locally_only{{:|\[}}`, `local_large_var_moved{{:|\[}}`, plus 5 more; representative positive checks include none declared, while negative checks include none declared. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `-Z stack-protector=all; -Z stack-protector=strong; -Z stack-protector=basic; -Z stack-protector=none; -C opt-level=2 -Z merge-functions=disabled`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `no explicit LLVM component gate`, and target availability gates `no `only-*` gate`. Ignored or unsupported configurations are recorded as `ignore-apple slightly different policy on stack protection of arrays; ignore-msvc stack check code uses different function names; ignore-nvptx64 stack protector is not supported; ignore-wasm32-unknown-unknown`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with LLVM stack-protector attributes, Rust `-Z stack-protector` plumbing, target prologue emission, and compiletest revision matrices. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. The revision matrix increases drift risk because each compile-flag combination can exercise a different ABI or target option path. The explicit ignore gates document known unsupported or policy-different targets; removing them can create noisy cross-target failures. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 345 source lines and 15 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
