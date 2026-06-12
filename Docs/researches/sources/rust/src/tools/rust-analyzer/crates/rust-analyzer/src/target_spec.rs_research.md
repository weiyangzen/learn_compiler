# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/target_spec.rs

## Purpose

`target_spec.rs` models the build/test/run target associated with a Rust file or crate and converts runnable/test information into command-line arguments. It supports Cargo workspaces and `project.json` workspaces, including features, target flags, override command placeholders, and shell runnable templates.

## Important APIs/Data Structures

- `TargetSpec` is an enum over `Cargo(CargoTargetSpec)` and `ProjectJson(ProjectJsonTargetSpec)`.
- `TargetSpec::for_file` finds the first crate for a file from analysis and asks the snapshot for its target spec.
- `TargetSpec::target_kind` exposes the underlying `TargetKind`.
- `CargoTargetSpec` stores workspace root, manifest path, package name/id, target name/kind, crate id, required features, allowed features, and optional sysroot root.
- `ProjectJsonTargetSpec` stores a label, target kind, shell runnable templates, and project root.
- `ProjectJsonTargetSpec::runnable_args` selects a configured runnable template and replaces placeholders such as `{label}`, `{test_id}`, `{test_pattern}`, and `{bench_id}`.
- `CargoTargetSpec::runnable_args` builds cargo subcommand arguments and executable arguments for `RunnableKind`.
- `CargoTargetSpec::override_command` expands configured override commands with placeholders like `${package}`, `${target_arg}`, `${target}`, `${test_name}`, `${exact}`, `${include_ignored}`, and `${executable_args}`.
- `CargoTargetSpec::push_to` appends package and target-selection flags.
- Private `required_features` extracts a minimal feature list from `CfgExpr`.

## Control Flow

For a file, `TargetSpec::for_file` asks analysis for crates containing the file and returns no spec if there is not exactly a usable first crate. For runnables, callers then branch by target type.

Cargo runnable argument generation starts with a subcommand based on `RunnableKind`: tests and test modules use configured test command, benches use bench command, doctests use `test --doc`, bins usually use `run`, and binary runnables targeting Cargo test targets use the test command. If a concrete target spec exists, `push_to` adds `--package` and the correct target flag unless this is a doctest. Feature handling then appends `--all-features`, selected config features that are allowed by the target, required target features, features implied by cfg expressions, and `--no-default-features`/extra cargo args.

Executable arguments are built separately. Test/bench/doctest kinds get test ids, `--exact` for path-based test ids where applicable, configured extra test binary args, and `--include-ignored` for tests. Bins get no executable args.

Override command generation chooses the correct configured override command by runnable kind, computes placeholders, splices `${executable_args}` into the argument vector when present, replaces target/package/test placeholders, and filters empty arguments.

`required_features` recursively extracts feature atoms from cfg expressions. `all(...)` collects all contained features; `any(...)` takes the first branch that yields a feature set, producing a minimal enabling set.

## Dependencies

This file depends on `GlobalStateSnapshot`, `ide` runnable/test/crate types, `project_model` Cargo/project-json types, cargo metadata package IDs, `cfg::CfgExpr`, `hir::sym`, `FxHashSet`, `triomphe::Arc`, and VFS absolute paths.

## Integration Points

`lsp/to_proto.rs` uses `TargetSpec`, `CargoTargetSpec::runnable_args`, `override_command`, and `ProjectJsonTargetSpec::runnable_args` to produce `lsp_ext::Runnable` values for run/debug/code-lens/test explorer features.

`GlobalStateSnapshot::target_spec_for_crate` supplies the specs from the active crate graph/workspace model built by `reload.rs`. Config-driven runnable settings and cargo feature settings flow through `snap.config`.

## Risks

Command-line argument generation is user-visible and toolchain-sensitive. Incorrect target flags, package names, cwd, or feature filtering can run the wrong test/binary or fail only in multi-target workspaces.

Override command placeholder expansion is flexible but brittle. Empty placeholder results are filtered, `${executable_args}` is position-sensitive, and target placeholders differ by target kind.

Feature selection must balance config-selected features, target `required-features`, and cfg-derived minimum features. Incorrect deduplication or filtering can silently skip runnable targets behind optional features.

`ProjectJsonTargetSpec` depends on template kind matching and placeholder strings. Missing templates return `None`, so callers must handle absent runnables.

## Test/Build Signals

The file includes `test_cfg_expr_minimal_features_needed`, covering feature extraction from simple `feature`, `all`, `any`, and non-feature cfg expressions.

Broader validation should include runnable/code lens tests for Cargo bins, libs, tests, benches, examples, doctests, project-json runnables, override commands, required features, selected/all features, no-default-features, and path-vs-name test IDs. `cargo test -p rust-analyzer` with runnable handler tests is the relevant build signal.
