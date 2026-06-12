# Research: sources/rust/src/bootstrap/src/core/build_steps/test.rs

## Purpose

This file defines most build-and-run steps behind `./x.py test` in Rust bootstrap. It maps user-visible paths, aliases, and default test selections to `Step` implementations that build tools, prepare staged compilers and sysroots, and run cargo, compiletest, doctest, documentation, distcheck, bootstrap, codegen backend, and remote-test workflows.

The module is intentionally broad: it is the test-side orchestration layer for bootstrap rather than the implementation of individual tools. It delegates tool construction to `core::build_steps::tool`, compiler/sysroot construction to `compile`, documentation preparation to `doc`, distribution artifacts to `dist`, and actual command execution to `BootstrapCommand`, `run_cargo_test`, `prepare_cargo_test`, and `try_run_tests`.

## Important APIs and Data Structures

- `Step` implementations are the core public surface. Important step structs include `CrateBootstrap`, `Linkcheck`, `HtmlCheck`, `Cargotest`, `Cargo`, `RustAnalyzer`, `Rustfmt`, `Miri`, `CargoMiri`, `CompiletestTest`, `Clippy`, `RustdocTheme`, `RustdocGUI`, `Tidy`, `Coverage`, `MirOpt`, `BookTest`, `ErrorIndex`, `CrateLibrustc`, `Crate`, `CrateRustdoc`, `RemoteCopyLibs`, `Distcheck`, `BootstrapPy`, `Bootstrap`, `TierCheck`, `LintDocs`, `RustInstaller`, `TestHelpers`, `CodegenCranelift`, `CodegenGCC`, `TestFloatParse`, `CollectLicenseMetadata`, and `RemoteTestClientTests`.
- `Compiletest` is an internal step, not directly selected by users. It holds `test_compiler`, `target`, `mode: CompiletestMode`, `suite`, source `path`, and optional `compare_mode`.
- `test!` macro declares compiletest-backed suite steps such as `Ui`, `Crashes`, `CodegenLlvm`, `Debuginfo`, `RustdocHtml`, `RunMake`, and `AssemblyLlvm`.
- `test_book!` macro declares book doctest steps and wraps them through `BookTest`.
- `Coverage` is hand-written because one suite can run under multiple `CompiletestMode`s.
- `MirOpt` is hand-written because blessing runs extra synthetic and cross targets.
- `run_cargo_test` wraps `prepare_cargo_test`, timing, test grouping, metrics, and `add_flags_and_try_run_tests`.
- `prepare_cargo_test` converts a bootstrap `Cargo` command into `BootstrapCommand`, appends common cargo/libtest flags, sets dynamic library paths, handles remote runners, and propagates `--bless`.
- `markdown_test` runs `rustdoc --test` on generated or source markdown files.
- `testdir` standardizes test output under `<out>/<host>/test`.

## Control Flow

Each `Step` follows the bootstrap pattern:

1. `should_run` registers path selectors, aliases, suite paths, or crate selectors.
2. `is_default_step` decides whether the step runs during default `x test`.
3. `make_run` computes compilers, targets, crates, or selected modes and calls `builder.ensure`.
4. `run` prepares prerequisites and executes the actual test command.
5. `metadata` supplies structured test identity for reporting where implemented.

Tool self-tests usually call `tool::prepare_tool_cargo` with `Kind::Test`, then `run_cargo_test`. Examples include bootstrap tools, cargo self-tests, rust-analyzer, rustfmt, compiletest self-tests, rust-installer, and remote-test-client.

Compiletest suite steps produced by `test!`, plus `Coverage` and `MirOpt`, delegate to internal `Compiletest`. `Compiletest::run` rejects unsafe stage0 usage unless explicitly allowed, prepares host and target std, builds special dependencies such as `run-make-support`, rustdoc, jsondoc tools, coverage-dump, test helpers, and remote copied libs, then passes a large set of command-line options to `src/tools/compiletest`. It handles codegen backend overrides, compare mode, bless, force rerun, no capture, filtering, Android/debugger discovery, LLVM/LLD paths, C/C++ toolchain flags, remote runners, sanitizer/profiler flags, git/channel metadata, and optional second compare-mode execution.

Documentation test flow splits between external books and local docs. External books run through the `rustbook` wrapper and record toolstate. Local docs traverse markdown files and call `rustdoc --test` directly. Error index tests generate markdown through `error_index_generator` and then doctest it.

Remote testing is centralized by `RemoteCopyLibs`: for remote targets it builds std, builds the target-side remote test server, spawns an emulator through the bootstrap-built remote test client, and pushes dynamic libraries.

Distcheck flow unpacks produced tarballs into temp directories, runs configure and `make check` for the plain source tarball, checks `rust-src` lockfile generation, and checks `rustc-dev` cargo metadata.

## Dependencies

- `core::builder`: `Builder`, `Compiler`, `RunConfig`, `ShouldRun`, `Step`, `StepMetadata`, `Kind`, aliases, and crate descriptions.
- `core::build_steps::tool`: tool steps, `Tool`, `SourceType`, `RustcPrivateCompilers`, `ToolTargetBuildMode`, and `prepare_tool_cargo`.
- `core::build_steps::compile`: std/rustc build steps, cargo helpers, artifact retention, and codegen-specific cargo env.
- `core::build_steps::doc`, `dist`, `llvm`, `gcc`, `synthetic_targets`, and `run`.
- `core::config`: target selection, subcommand parsing, completion/help helpers, and test target selection.
- `utils::exec`: `BootstrapCommand` and `command`.
- `utils::helpers`: dynamic library path handling, linker flags, Android/debugger support helpers, timing, path filtering, `up_to_date`, and target support checks.
- `utils::render_tests`: common test command execution wrappers.
- Standard library filesystem, environment, paths, collections, and iteration utilities.

## Integration Points

- Invoked by the bootstrap builder when `x.py test`, `x.py miri`, aliases, suite paths, or tool paths are selected.
- Uses `tool.rs` for building executable tools such as compiletest, cargo, rustbook, linkchecker, jsondocck/jsondoclint, coverage-dump, remote-test-client, collect-license-metadata, and run-make-support.
- Uses compile build steps to ensure staged `std`, `rustc`, rustdoc, codegen backends, debugger scripts, and rustc-private artifacts.
- Writes toolstate through `builder.save_toolstate` for external book/documentation tests.
- Feeds compiletest with paths to rustc, rustdoc, sysroot, LLVM tools, codegen backends, test helpers, remote runners, and target-specific toolchain settings.
- Respects CLI and configuration knobs including `--stage`, `--bless`, `--no-fail-fast`, `--test-args`, `--skip`, `--compare-mode`, `--pass`, `--run`, `--only-modified`, JSON output, verbose tests, codegen tests, sanitizer/profiler settings, rustdoc GUI browser version, and selected test targets.
- Integrates with CI expectations through default-step gating, `builder.config.is_running_on_ci`, toolstate, distcheck, and platform-specific skips.

## Risks

- The file is very large and multiplexes many domains; unrelated changes can accidentally affect broad `x test` behavior.
- Stage math is subtle. Several flows distinguish build compiler, test compiler, target compiler, query compiler, and top stage; mistakes can test the wrong compiler or link against the wrong sysroot.
- Dynamic library path handling is target- and mode-sensitive. Cargo, rustdoc doctests, Miri, rustc-private tools, Windows/MSVC, remote runners, and cross targets all need different paths.
- Compiletest argument construction is highly coupled to compiletest's CLI. New modes or renamed flags must be kept in sync with `compiletest.rs` and `src/tools/compiletest`.
- Some skip/default behavior is intentionally asymmetric, such as stage0 guards, rust-analyzer 32-bit skip, coverage alias skip limitations, codegen backend support checks, remote testing exclusions, and CI-only bootstrap tests.
- External dependencies such as nodejs, browser-ui-test, tidy, REUSE, Android tools, debuggers, LLVM tools, C/C++ compilers, and submodules can make failures environment-dependent.
- Toolstate updates for external docs depend on command success and are used by CI policy; false `TestPass` or missing records can affect landing policy.

## Test and Build Signals

- Main validation signals are `./x.py test <path-or-alias>` invocations that trigger the corresponding `Step`.
- Compiletest suites emit grouped messages like `with compiletest suite=<suite> mode=<mode>` and can run a second pass with `--compare-mode`.
- Cargo-based tests go through `run_cargo_test`, which honors `--no-fail-fast`, `--message-format=json`, `--doc`, `--tests`, crate filters, libtest args, and verbose/quiet behavior.
- Stage0 compiletest use is intentionally a hard error unless `build.compiletest-allow-stage0=true`.
- Default CI-sensitive signals include bootstrap Python/Rust tests, toolstate-producing book tests, distcheck smoke tests, codegen backend tests when enabled, and collect-license-metadata checks.
- Remote target signals include successful emulator spawn and dynamic library push through `remote-test-client`.
- Environment-specific skips or warnings are part of the expected signal, such as missing HTML tidy, unsupported codegen backend target, unavailable rustdoc GUI browser version, and lint-docs below stage 2.
