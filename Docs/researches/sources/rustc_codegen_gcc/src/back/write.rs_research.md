# Research: sources/rustc_codegen_gcc/src/back/write.rs

## Purpose

`back/write.rs` turns a completed `ModuleCodegen<GccContext>` into requested output artifacts: object files, assembly, placeholder LLVM assembly, bitcode-style LTO objects, and combined LTO objects.

## Important APIs/Data Structures

- `codegen()` is the main emission function used for normal and LTO modules.
- `save_temp_bitcode()` is the hook for `-Csave-temps`, currently unimplemented when enabled.
- `ModuleConfig`, `EmitObj`, `BitcodeSection`, and `OutputType` drive which files are emitted.
- `LtoMode` determines whether object emission is direct, fat-LTO two-stage, or non-fat combined output.

## Control Flow

`codegen()` computes per-CGU temporary paths for bitcode and objects, optionally emits LTO-capable object files as bitcode stand-ins, writes an empty LLVM assembly placeholder for `emit_ir`, emits assembly when requested, and then handles object emission. Normal object output calls `compile_to_file(OutputKind::ObjectFile)`. Fat LTO adds LTO options, links input objects into a temporary `.lto` artifact, creates a fresh GCC context with `-x lto`, applies PIC options, and compiles that LTO input into the final object path. `EmitObj::Bitcode` links or copies the bitcode path to the object path and removes temporary bitcode when needed.

## Dependencies

The file depends on libgccjit `Context` and `OutputKind`, rustc codegen write configuration, output filename generation, split debuginfo options, `link_or_copy`, `ensure_removed`, diagnostic emission via `CopyBitcode`, and `gcc_util::add_pic_option()`.

## Integration Points

`base.rs` produces `ModuleCodegen<GccContext>` values consumed here. `back/lto.rs` calls `codegen()` after preparing monolithic fat-LTO input. Environment variables such as `CG_GCCJIT_DUMP_MODULE_NAMES`, `CG_GCCJIT_DUMP_ALL_MODULES`, `CG_GCCJIT_DUMP_MODULE`, and `CG_GCCJIT_DUMP_TO_FILE` integrate local reproducer and dump workflows.

## Risks

`save_temp_bitcode()` panics when `save_temps` is true. `emit_ir` writes an empty file rather than real IR. Fat LTO relies on driver-option ordering and a second GCC context using `-x lto`. Some LTO warning suppression is hard-coded. Object and bitcode terminology is overloaded because GCC LTO objects stand in for LLVM bitcode.

## Test/Build Signals

Build signals include `--emit=obj`, `--emit=asm`, `--emit=llvm-ir`, `--emit=llvm-bc`, full bitcode embedding, and fat-LTO builds. Runtime diagnostics should be checked for failed bitcode copy. Environment dump modes should be smoke-tested because they call libgccjit dumping APIs.
