# Research: sources/rust/library/compiler-builtins/compiler-builtins/build.rs

## Purpose
This build script configures target cfgs, memory intrinsic availability, compiler-rt linking, and optional compilation of C/assembly runtime sources.

## Important APIs/Data Structures
Important functions are `main`, `configure_check_cfg`, `c::compile`, and `build_aarch64_out_of_line_atomics_libraries`. The `Sources` map tracks symbol-to-source choices and prefers architecture-specific sources over generic ones.

## Control Flow
`main` loads target configuration, emits rerun directives and libm configure cfgs, forces `mem` for freestanding-like targets, sets `mem_unaligned` and `kernel_user_helpers`, suppresses C builds for selected targets, and invokes `c::compile` only when `unmangled-names`, `c`, and target policy allow it. The C compiler setup selects sources by architecture/OS/ABI, removes unsupported assembly, requires `RUST_COMPILER_RT_ROOT` or `LLVM_COMPILER_RT_LIB`, emits optimized-c cfgs, and compiles or links the runtime archive.

## Dependencies
It depends on `../libm/configure.rs`, Cargo build-script cfg output, environment variables, `cc`, compiler-rt source layout, target triples, and host filesystem access.

## Integration Points
Generated cfgs such as `mem_unaligned`, `kernel_user_helpers`, and `<symbol>="optimized-c"` affect Rust modules through `intrinsics!`/shim selection. AArch64 outlined atomics are generated from compiler-rt `lse.S` with per-symbol wrappers.

## Risks
The file encodes many target-specific exceptions; source list drift relative to compiler-rt can cause missing or duplicate symbols. Environment variables control whether external compiler-rt is linked or compiled, so CI setup must be exact. AArch64 atomics require unique object names and correct macro defines.

## Test/Build Signals
`ci/run.sh` symbol-check combinations are the main safety net for duplicate symbols, undefined references, missing intrinsics, and feature matrix regressions.
