# Research: sources/rust/tests/run-make/output-type-permutations/rmake.rs

## Purpose

`sources/rust/tests/run-make/output-type-permutations/rmake.rs` is the run-make harness for the `output-type-permutations` case, a run-make regression test for output type permutations. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo.rs`, `foo.rs`, `foo.rs`, `foo.rs`, `foo.rs`, `foo.rs`, `foo.rs`, `foo.rs`, `foo.rs`, `foo.rs`; plus 25 more. It exercises crate-type selections `rlib,dylib,staticlib`, `bin`, `rlib`, `rlib`, `rlib`, `dylib`, `dylib`, `dylib`, `staticlib`, `staticlib`; plus 9 more. Notable rustc/linker flags include `--emit=asm=asm-emit3/foo`, `--emit=llvm-ir=llvm-ir-emit3/foo`, `--emit=llvm-bc=llvm-bc-emit3/foo`, `--emit=obj=obj-emit3/foo`, `--emit=link=rlib3/foo`, `--emit=link=staticlib3/foo`, `--emit=asm=staticlib-all2/asm`, `--emit`, `llvm-ir=staticlib-all2/ir`, `--emit=llvm-bc=staticlib-all2/bc`, `--emit`, `obj=staticlib-all2/obj`, `--emit=link=staticlib-all2/link`. Harness calls observed: `rustc`, `run`, `create_dir`, `rename`, `remove_file`, `shallow_find_files`.

## Important APIs/Data Structures

- Functions/entry points: `assert_expected_output_files`, `main`.
- Data/module items: structs `Expectations`; enums none declared directly; statics none declared directly; modules none declared directly.
- Key macros: `assert_eq!`.
- Run-make helper imports: `bin_name`, `dynamic_lib_name`, `filename_not_in_denylist`, `rfs`, `rust_lib_name`, `rustc`, `shallow_find_files`, `static_lib_name`.
- Harness APIs used in flow: `rustc`, `run`, `create_dir`, `rename`, `remove_file`, `shallow_find_files`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `bin_name`, `dynamic_lib_name`, `filename_not_in_denylist`, `rfs`, `rust_lib_name`, `rustc`, `shallow_find_files`, `static_lib_name`.
- Local same-test siblings include `foo.rs`.

## Integration Points

This is the integration driver for `output-type-permutations`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
