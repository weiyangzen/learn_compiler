# Research: sources/rust/tests/assembly-llvm/wasm_exceptions.rs

## Purpose

`sources/rust/tests/assembly-llvm/wasm_exceptions.rs` is a Rust compiler assembly test that checks WebAssembly exception-handling codegen for cleanup and rethrow paths under `panic=unwind` and `+exception-handling`. It uses `emit-asm` output and the revisions `single implicit revision` to make target-specific backend output observable.

## Important APIs and Data Structures

Important source items are functions `may_panic`, `log_number`, `drop`, `test_cleanup`, `test_rtry`; types `LogOnDrop`. Relevant attributes and crate features include `#[no_mangle]`; feature gates are core_intrinsics. The FileCheck surface is centered on labels `test_cleanup:`, `test_rtry:`; representative positive checks include `try_table (catch_all_ref 0)`, `call may_panic`, `end_try_table`, `call log_number`, `throw_ref`, `try_table (catch __cpp_exception 0)`, `end_function`, while negative checks include `call`, `throw_ref`. These items are not application APIs; they are deliberately shaped probes for ABI, section, relocation, sanitizer, SIMD, stack, or target-header behavior.

## Control Flow

Compiletest reads the `//@` directives, builds the file with `-C target-feature=+exception-handling; -C panic=unwind`, selects the requested target/revision, emits assembly or linked PTX, and then matches the checked output. At runtime-equivalent source level, control flow is minimal: The Rust functions are intentionally small and mostly exist to force ABI, relocation, sanitizer, stack, or instruction-selection decisions into observable assembly. The important transitions are from Rust item definitions to LLVM IR, from LLVM IR to target assembly/PTX, and finally from emitted text to `CHECK`/`CHECK-NOT` assertions.

## Dependencies

The test depends on compiletest assembly-output support, LLVM backend components `no explicit LLVM component gate`, and target availability gates `only-wasm32`. Ignored or unsupported configurations are recorded as `no explicit ignore gate`. Auxiliary crates are no aux-build crate. Source-level dependencies are limited to items visible in the file, such as `minicore`, `core`/`std` substitutes, `extern` declarations, compiler intrinsics, inline assembly, and target attributes declared directly in the source.

## Integration Points

This file integrates with the WebAssembly backend and Rust target-feature handling for assembly text output. Its checks protect the compiler contract between Rust attributes/options and the emitted target text, so failures usually point to codegen option plumbing, LLVM backend changes, target specification updates, or assembly printer changes rather than normal library behavior.

## Risks

FileCheck patterns are coupled to backend spelling, instruction scheduling, symbol decoration, and LLVM version behavior. Unsafe ABI-sensitive signatures mean small Rust type or attribute changes can alter the checked assembly contract. Because the assertions inspect exact assembly-level details, benign backend improvements can require careful pattern updates, but broadening patterns too far would weaken coverage of the ABI or target contract being protected.

## Test and Build Signals

Primary signals are successful compiletest execution for the listed revisions, availability of the required LLVM components, and the presence or absence of the checked assembly fragments. This file has 67 source lines and 16 check directives; useful review signals are changes to `//@ compile-flags`, target gates, checked labels, checked symbol names, and any source type/signature that can alter ABI lowering.
