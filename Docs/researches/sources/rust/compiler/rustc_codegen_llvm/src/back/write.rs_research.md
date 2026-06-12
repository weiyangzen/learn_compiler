# Research: sources/rust/compiler/rustc_codegen_llvm/src/back/write.rs

## Purpose

`back/write.rs` drives the LLVM backend's target-machine creation, diagnostic handling, pre-codegen optimization, bitcode embedding, object/assembly/IR emission, GPU offload packaging, and artifact profiling. It is the main bridge between rustc's generic codegen scheduling and LLVM's optimization and emission APIs.

## Important APIs and Data Structures

- `llvm_err` emits fatal rustc diagnostics augmented with LLVM's last error when present.
- `create_informational_target_machine`, `create_target_machine`, and `target_machine_factory` build `OwnedTargetMachine` instances from session and module settings.
- Conversion helpers map rustc optimization, relocation, code model, and float ABI settings to LLVM enums.
- `DiagnosticHandlers` installs and restores LLVM context diagnostic handlers for optimization, LTO, and codegen stages.
- `CodegenDiagnosticsStage` labels diagnostics and remark output by pipeline stage.
- `AutodiffStage` controls pre-autodiff, during-autodiff, and post-autodiff optimization behavior.
- `llvm_optimize` invokes `LLVMRustOptimize` with pass, sanitizer, PGO, plugin, self-profiling, LTO, offload, and autodiff settings.
- `optimize` runs pre-link module optimization and captures ThinLTO buffers/summaries when needed.
- `codegen` emits bitcode, embedded bitcode, LLVM IR, assembly, object files, split DWARF outputs, and final `CompiledModule` metadata.
- `bitcode_section_name`, `embed_bitcode`, `create_msvc_imps`, and artifact-size helpers support object compatibility and profiling.

## Control Flow

Target-machine setup translates session options into stable C strings and backend flags, then returns a closure that creates `OwnedTargetMachine` values for concrete split-DWARF and object paths. Optimization installs diagnostic handlers, optionally saves pre-optimization bitcode, chooses the LLVM pre-link stage based on LTO mode, obtains embedded ThinLTO buffers when required, and calls `llvm_optimize`.

`llvm_optimize` configures autodiff-related pass behavior, sanitizer instrumentation for non-LTO stages, PGO paths, extra passes/plugins, and LLVM self-profiling callbacks. It also rewrites GPU offload kernel functions by adding a leading dynamic pointer parameter, calls LLVM optimization, bundles GPU device images, and embeds host offload images when compiling a host module.

`codegen` installs codegen diagnostics, creates MSVC `__imp_` globals if needed, writes bitcode and ThinLTO-embedded bitcode, optionally emits LLVM IR with demangled symbol printing, emits assembly from a cloned module when object output is also needed, writes object files and optional `.dwo` files, records instruction/artifact stats, and converts the module into `CompiledModule` output metadata.

## Dependencies

This file depends on rustc session/codegen configuration types, output filename handling, self-profiling, diagnostics, `rustc_codegen_ssa` write abstractions, LLVM FFI functions, `OwnedTargetMachine`, LTO buffer types, profiling callbacks, GPU offload helpers, attribute queries, base global iteration, and common LLVM type/value helpers.

## Integration Points

`base.rs` creates LLVM modules that later flow through `optimize` and `codegen`. `lto.rs` uses `DiagnosticHandlers`, `save_temp_bitcode`, `bitcode_section_name`, `llvm_optimize`, and `codegen` for fat and ThinLTO. `attributes.rs` marks offload kernels that `llvm_optimize` rewrites. `archive.rs` and LTO both rely on embedded bitcode sections emitted here. Generic rustc codegen scheduling consumes the returned `CompiledModule`.

## Risks

This file has broad unsafe FFI exposure and many option interactions. Diagnostic handler lifetimes must restore previous LLVM handlers and free boxed state. Embedded bitcode sections need target-specific behavior for Mach-O, AIX, wasm, COFF, and ELF to avoid leaking into final linked artifacts. ThinLTO bitcode must be captured before later transformations. Offload rewriting assumes parameter naming and scalar passing conventions. Producing assembly and object code from the same module requires cloning to avoid LLVM corruption. Misconfigured sanitizer, PGO, autodiff, or plugin options can alter optimization legality.

## Test and Build Signals

Signals include successful `--emit` combinations for obj/asm/llvm-ir/llvm-bc, saved temps, split DWARF outputs, ThinLTO summaries, fat/thin/no-LTO builds, LLVM remark files, inline asm diagnostics, PGO and sanitizer builds, MSVC static data imports, and artifact-size self-profile records. Platform coverage should include ELF, COFF/MSVC, Mach-O, AIX, wasm, GPU offload device and host flows, and debug compression availability.
