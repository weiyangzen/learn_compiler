# Research: sources/meson/mesonbuild/modules/rust.py

## Purpose

This file implements Meson's `rust` extension module. It provides helpers for Rust-specific test generation, doctest wiring, bindgen invocation, procedural macro targets, Rust compiler target inspection, system-dependency wrapping, and Cargo workspace integration. The module translates Cargo package metadata into Meson targets and dependencies while preserving Meson's normal target construction and dependency override mechanisms.

## Important APIs/Data Structures

- `RustModule`: exported extension module with methods `test`, `doctest`, `bindgen`, `compiler_target`, `proc_macro`, `to_system_dependency`, and `workspace`.
- `RustWorkspace`: module object representing a Cargo workspace loaded through `interpreter.cargo`; exposes `packages`, `package`, and `subproject`.
- `RustCrate`: common package/subproject base exposing package metadata (`name`, `api`, `version`, `features`, `rust_args`, `env`, `rust_dependency_map`).
- `RustPackage`: configured workspace package that can emit Meson `library`, `proc_macro`, `shared_module`, `executable`, dependency lists, and dependency overrides.
- `RustSubproject`: Cargo subproject wrapper that returns an overridden Meson dependency for a selected Rust ABI.
- `dep_to_system_dependency()`: wraps a Meson dependency as `RustSystemDependency` with `--cfg system_deps_have_<name>`.
- Keyword schemas such as `RUST_TEST_KWS`, `_PROC_MACRO_KWS`, and the type-checking `TypedDict` declarations define the Meson-facing call contracts.

## Control Flow

`initialize()` constructs `RustModule`, which records whether the host Rust compiler exists and chooses an initial bindgen Rust target (`nightly` or the compiler version). `rust.test()` and `rust.doctest()` both route through `test_common()`, which validates that the base target uses Rust, strips user-provided harness flags that Meson owns, clones relevant target kwargs, creates a non-installed `Executable`, and returns test kwargs with Rust test protocol. `doctest()` additionally finds `rustdoc`, links the original library into the doctest harness, rewrites arguments into rustdoc's format, and attaches a `Doctest` object to the base target.

`bindgen()` validates the first input as a header, separates file dependencies from target dependencies, gathers clang arguments from machine properties, Rust target flags, C-like compiler defaults, include directories, dependencies, project/global language args, language standard options, and optional inline-wrapper support. It lazily finds `bindgen`, probes whether `--rust-target` is accepted, detects whether `--rust-edition` should be added, and creates a `CustomTarget` with a depfile.

Cargo workspace flow starts at `workspace()`: it requires a Cargo project, ensures Rust is enabled for host and build machines, applies feature choices to the Cargo interpreter, loads the workspace, ensures the subproject root exists, and returns `RustWorkspace`. `RustWorkspace.package()` loads a package into `RustPackage`; `subproject()` resolves and configures a Cargo subproject before returning `RustSubproject`. `RustPackage` methods merge Cargo-derived dependencies, dependency maps, rustc args, and edition defaults into Meson target kwargs before delegating to the interpreter's normal target builders.

## Dependencies

The module depends heavily on Meson's interpreter, build target classes, typed argument decorators, dependency API, compiler metadata, and Cargo support. It uses `mesonlib` for path checks, process execution, version comparison, and machine choices. Rust-specific compiler helpers include `parse_target` and `RustSystemDependency`. External programs include `bindgen` and `rustdoc`.

## Integration Points

This module integrates with Meson's public `import('rust')` API, target builders (`build_target`, `build_both_libraries`), dependency lookup and override tables, Cargo package resolution, environment properties for bindgen clang args, compiler option storage, and backend custom target generation. Generated tests are registered through `interpreter.make_test()`, while Cargo subprojects are configured through `interpreter.do_subproject(..., force_method='cargo')`.

## Risks

The implementation mutates kwargs in several paths, so callers and future maintainers must preserve copy boundaries where Meson reuses structures. Cargo dependency naming and ABI resolution are subtle, especially around `proc-macro`, static/shared variants, and cross builds. `bindgen()` mixes arguments from several sources and can produce incompatible clang flags if no C-like compiler is configured. Doctests are skipped for cross builds needing wrappers and require `rustdoc`; argument validation is strict because rustdoc splits test args on whitespace. The workspace APIs require a configured Cargo project and currently reject unimplemented dev dependency handling.

## Test/Build Signals

Strong signals would include Meson unit or integration tests covering `rust.test`, `rust.doctest`, `rust.bindgen` with C and C++ headers, proc macro creation, `rust.compiler_target`, and Cargo workspace package/subproject flows. Build-time signals include successful custom target generation for bindgen, correct dependency overrides for Cargo crates, warnings for unsupported bindgen compiler discovery, and doctest registration without directly adding the hidden test executable to the backend build graph.
