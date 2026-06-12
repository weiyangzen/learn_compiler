# Research: sources/rust/compiler/rustc_codegen_gcc/src/back/write.rs

## Purpose

`back/write.rs` emits backend outputs for a completed GCC codegen module: bitcode-like LTO objects, assembly, object files, dumps/reproducers, LTO-combined objects, and `CompiledModule` metadata for rustc.

## Important APIs and Data Structures

- `codegen()` is the main finalization entry point.
- `save_temp_bitcode()` is a save-temps hook placeholder and is currently unimplemented when used.
- It consumes rustc `CodegenContext`, `ModuleConfig`, `EmitObj`, `BitcodeSection`, and `ModuleCodegen<GccContext>`.
- It uses backend `LtoMode` to choose normal object output, fat LTO object combining, or non-fat combined object output.

## Control Flow

`codegen()` starts a profiler activity, computes temporary bitcode and object paths, emits LTO/bitcode object data when needed, writes an empty LLVM IR file when `emit_ir` is requested, emits assembly when requested, then handles object emission. Normal object mode calls `compile_to_file(ObjectFile)`. LTO mode adds GCC driver options, may compile an intermediate `.lto` executable-like object, then invokes a second GCC context with `-x lto` to produce the final object. Bitcode-only object mode links or copies the bitcode output to the object path and removes temporary bitcode when appropriate. Finally it converts the module into `CompiledModule`.

## Dependencies

The file depends on libgccjit output kinds, rustc_codegen_ssa write/link helpers, profiling, diagnostics, filesystem utilities, target split-debuginfo settings, `add_pic_option`, and backend error types.

## Integration Points

All non-JIT module output flows through this file. `back/lto.rs` delegates final fat-LTO emission here. Environment variables such as `CG_GCCJIT_DUMP_MODULE_NAMES`, `CG_GCCJIT_DUMP_ALL_MODULES`, `CG_GCCJIT_DUMP_MODULE`, and `CG_GCCJIT_DUMP_TO_FILE` integrate with debugging and reproducer generation.

## Risks

The GCC "bitcode" path is represented by object files with LTO options, not LLVM bitcode, so rustc expectations require careful matching. `save_temp_bitcode()` is unimplemented for `save_temps`. Fat LTO uses a two-step GCC invocation and driver options whose ordering matters. Dumping reproducers can hit libgccjit issues noted in comments.

## Test and Build Signals

Signals include successful object, assembly, bitcode-only, and LTO builds; correct output files in rustc temp paths; successful `CG_GCCJIT_DUMP_*` debugging output; and `CompiledModule` metadata matching emitted artifacts.
