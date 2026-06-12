# Research: sources/rust/src/bootstrap/src/core/build_steps/check.rs

## Purpose
This file implements bootstrap `check`-style build steps for the standard library, compiler, codegen backends, and tools. These steps produce metadata-only artifacts where possible to provide fast validation.

## Important APIs/Data Structures
Key step structs include `Std`, `Rustc`, `CraneliftCodegenBackend`, `GccCodegenBackend`, and macro-generated tool steps such as `Rustdoc`, `Clippy`, `Miri`, `Rustfmt`, `RustAnalyzer`, `Bootstrap`, `Compiletest`, and `Tidy`. Internal structures `RmetaSysroot`, `PrepareRustcRmetaSysroot`, `PrepareStdRmetaSysroot`, and `CompilerForCheck` manage `.rmeta` artifacts and build compiler selection.

## Control Flow
`Std` checks library crates and may run a second check for tests/benches/examples after adding libtest metadata to the sysroot. `Rustc` prepares a compiler for check mode, configures Cargo, and runs with `ArtifactKeepMode::OnlyRmeta`. `prepare_compiler_for_check` selects the appropriate stage compiler and rmeta sysroots based on `Mode`. Codegen backend steps check Cranelift or GCC backends. The `tool_check_step!` macro generates similar `Step` implementations for tools, all delegating to `run_tool_check_step`.

## Dependencies
The file depends on builder infrastructure (`Builder`, `Step`, `RunConfig`, `ShouldRun`, `Cargo`, `Kind`, `Mode`), compile helpers (`run_cargo`, `rustc_cargo`, `std_cargo`, `add_to_sysroot`), tool helpers (`prepare_tool_cargo`, `get_tool_target_compiler`), build stamps, target selection, and codegen backend enums.

## Integration Points
It connects `x check` path selection and aliases to Cargo invocations for `library`, `compiler`, codegen backends, and tools. It also provides rmeta sysroots for rustc_private tools and codegen crates without polluting the actual compiler sysroot.

## Risks
Stage selection is complex, especially cross-checking rustc where comments note a stage-numbering hack. Rmeta sysroot copying must avoid mixing incompatible artifacts. Vendor mode skips GCC backend checking. Tool default behavior and feature allowances must remain synchronized with each tool's Cargo manifest.

## Test/Build Signals
Signals include `x check library`, `x check compiler`, `x check rustc_codegen_cranelift`, `x check rustc_codegen_gcc`, and tool checks such as clippy, miri, rustfmt, rust-analyzer, and rustdoc. Stamp correctness and `OnlyRmeta` artifact handling are key build signals.
