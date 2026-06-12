# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/bench.rs

## Purpose

`bench.rs` benchmarks compile time and runtime for cg_clif against rustc/LLVM using the pinned `ebobby/simple-raytracer` repository and `hyperfine`.

## Important APIs/Data Structures

Important APIs are `benchmark(dirs, compiler)` and `hyperfine_command(warmup, runs, prepare, cmds, markdown_export)`. Important data includes `SIMPLE_RAYTRACER_REPO`, `BENCH_RUNS`, generated executable paths, markdown output paths, and optional `GITHUB_STEP_SUMMARY` output.

## Control Flow

`benchmark` checks for `hyperfine`, fetches and patches the raytracer, derives cargo/rustc commands for LLVM debug, cg_clif debug, and cg_clif release builds, runs a compile benchmark with a clean prepare command, writes summary markdown, then benchmarks the produced executables from the build directory.

## Dependencies

Dependencies include `GitRepo`, `Dirs`, `Compiler`, `get_file_name`, `spawn_and_wait`, Cargo, rustc, the cg_clif wrapper, hard-link-compatible build outputs, `hyperfine`, and optional GitHub Actions step summaries.

## Integration Points

The module is called by the `bench` command after `main.rs` has built a sysroot. It integrates with the same downloaded-source and patched-repo mechanism as tests and ABI Cafe.

## Risks

Risks include shell-constructed command strings with paths, missing `hyperfine`, benchmark noise, stale target directories, and target-specific executable naming. The workload is narrow and should not be treated as a full performance characterization.

## Test/Build Signals

Signals are a successful `./y.sh bench`, creation of `build/bench_compile.md` and `build/bench_run.md`, completed `hyperfine` runs, and optional summary sections in `GITHUB_STEP_SUMMARY`.
