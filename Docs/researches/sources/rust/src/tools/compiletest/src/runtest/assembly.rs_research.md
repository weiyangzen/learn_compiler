# Research: sources/rust/src/tools/compiletest/src/runtest/assembly.rs

## Purpose
This module implements the assembly test mode. It compiles a Rust test to assembly-like output and optionally verifies the generated file with LLVM FileCheck directives embedded in the source.

## Important APIs/Data Structures
- `TestCx::run_assembly_test` is the mode entry point.
- `compile_test_and_save_assembly` builds a rustc command that writes `<output_base>.s`.
- The `assembly-output` directive selects `Emit::Asm`, `Emit::LinkArgsAsm`, or no extra emit flag for ptx-linker cases.
- It reuses `CompilerKind::Rustc`, `TargetLocation::ThisFile`, `AllowUnused::No`, and `LinkToAux::Yes`.

## Control Flow
The runner first requires `--llvm-filecheck`. It compiles the test according to the requested assembly output kind. If compilation fails, it reports the compiler result. Unless `skip-filecheck` is set, it then invokes the shared `verify_with_filecheck` helper against the generated assembly file.

## Dependencies
This file depends on `camino::Utf8PathBuf` and shared `runtest` command-building types. The actual external tool dependency is LLVM FileCheck, supplied through `Config`.

## Integration Points
It integrates with `TestMode::Assembly` dispatch in `runtest.rs` and with test-file directives parsed into `TestProps`. The central `make_compile_args` function adds assembly/codegen-specific rustc flags such as source-order preservation and disabled debug assertions.

## Risks
- Missing or misspelled `assembly-output` directives are fatal.
- Different backends use different output mechanisms, so adding a new backend requires updating directive handling.
- FileCheck prefix behavior is inherited from the shared verifier and can be affected by revision names and custom flags.

## Test/Build Signals
Successful assembly tests produce an `.s` output file, return a successful rustc status, and pass FileCheck unless explicitly skipped. Failures are surfaced as compile failure or FileCheck verification failure with captured command output.
