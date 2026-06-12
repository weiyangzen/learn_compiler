# Research: sources/rustc_codegen_gcc/src/gcc_util.rs

## Purpose

`gcc_util.rs` configures new libgccjit contexts and translates rustc target options/features into GCC command-line options and function-feature names.

## Important APIs/Data Structures

- `global_gcc_features()` computes backend feature strings from target spec, command-line target features, and retpoline-related flags.
- `to_gcc_features()` maps Rust feature names to GCC names, especially for x86/x86_64 and AArch64.
- `target_cpu()` resolves explicit or target-default CPU names, including `native` under the master feature.
- `new_context()` creates and configures a fresh libgccjit `Context`.
- `add_pic_option()` maps rustc relocation models to GCC PIC/PIE command-line and driver options.

## Control Flow

`global_gcc_features()` accumulates implicit target features first, then explicit `-Ctarget-feature` settings, then flag-derived features so later entries can override earlier ones. `new_context()` creates a GCC context, applies x86 Intel assembly syntax, enables special function-name characters and output identification under the master feature, configures exceptions, AVX workaround behavior, user-provided GCC arguments from `llvm_args`, Rust-required semantics such as no strict aliasing and wrapping signed overflow, code model, relocation model, target CPU, function/data sections, and environment-controlled dump/verbosity options.

## Dependencies

The file depends on libgccjit `Context` and `Version`, rustc session and target feature helpers, `SmallVec`, target architecture and relocation model definitions, environment variables, and rustc interface version information under the master feature.

## Integration Points

`base.rs` uses `new_context()` for normal CGU codegen. `back/lto.rs` uses it when creating a fallback LTO module. `back/write.rs` uses `add_pic_option()` for second-stage fat-LTO compilation. `attributes.rs` uses `to_gcc_features()` for per-function target attributes.

## Risks

The function reuses `llvm_args` as raw GCC command-line options, which is practical but semantically surprising. `target-cpu=native` is unimplemented without the master feature. Some feature mappings are best-effort and may lag GCC naming or target support. Unsupported relocation models only print to stderr. The unconditional x86_64 AVX workaround can affect requested target-feature behavior unless AVX is explicitly disabled.

## Test/Build Signals

Signals include compiling with varied `-Ctarget-cpu`, `-Ctarget-feature`, code models, relocation models, function-section settings, panic unwind/abort modes, x86 and AArch64 feature-heavy code, and dump environment variables such as `CG_GCCJIT_DUMP_GIMPLE`, `CG_GCCJIT_VERBOSE`, and `CG_GCCJIT_KEEP_INTERMEDIATES`.
