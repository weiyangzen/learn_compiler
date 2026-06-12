# Research: sources/meson/mesonbuild/cargo/interpreter.py

## Purpose

`interpreter.py` converts Cargo workspaces and packages into Meson AST. It loads `Cargo.toml` and `Cargo.lock`, resolves package versions and features, synthesizes wrap providers for crates, evaluates target cfg dependencies, and emits Meson Rust module calls that build libraries and expose dependencies.

## Important APIs and Data Structures

- Helper names `_dependency_name()`, `_extra_args_varname()`, `_extra_deps_varname()`, `_parse_git_url()`, and `load_cargo_lock()`.
- `PackageConfiguration` tracks enabled features, required dependencies, optional dependency feature requests, and resolved dependency package states.
- `PackageState` wraps a normalized `Manifest` with workspace location, download/subproject identity, Cargo environment variables, lint/env/rustc args, supported ABIs, library names, and dependency names.
- `PackageKey(package_name, api)` keys global package resolution by crate name and Cargo-compatible API version.
- `WorkspaceState` tracks workspace metadata, member packages, package-name-to-member mapping, and required build members.
- `Interpreter` owns manifest/workspace/package caches, Cargo.lock-derived wraps, selected features, workspace loading, dependency resolution, feature propagation, cfg collection, and AST creation.

## Control Flow

Construction optionally loads `Cargo.lock`, converts registry/git packages into wrap definitions, merges them into the wrap resolver, and records lock/manifest files as build definitions. `load_workspace()` loads a root manifest, builds a `WorkspaceState`, and prepares default members. Preparation creates package configuration, merges enabled target dependencies via `eval_cfg()`, adds implicit optional dependency features, recursively resolves non-optional dependencies, and propagates requested features.

Dependency resolution first reuses already loaded packages by `PackageKey`, then handles workspace path dependencies, git dependencies, Cargo.lock package selection, and wrap providers. Version constraints are converted through `cargo.version`, and resolved lock versions update dependency requirements. Feature enabling recursively follows normal features, `dep:name` entries, and `dep/feature` forwarding, including deferred forwarding for optional dependencies not yet selected.

`interpret()` emits a `CodeBlockNode`. Workspace interpretation loads nested wrap files, orders required members so path dependencies precede dependents, emits root package code or `subdir()`/`subproject()` calls, and prepends `project()`, `import('rust')`, and `rust.workspace()`. Package interpretation emits Cargo workspace package selection, feature reporting, dependency feature checks, optional `meson` subdir hooks, Rust library/proc-macro creation, `declare_dependency()`, and `pkg_obj.override_dependency()`.

## Dependencies

The file depends on Cargo helpers (`builder`, `version`, `cfg`, `toml`, `manifest`), Meson core data, logging, wrap resolution, machine choices, version comparison, and Rust compiler APIs. It expects the Rust compiler object to provide cfg data, check-cfg support, native env-set flags, and external Rust args through Meson's environment/coredata.

## Integration Points

This is the main bridge between Cargo and Meson. It integrates with `mesonbuild.wrap` for registry/git crates, the Rust Meson module through generated `rust.workspace()`, `pkg_obj.library()`, and `pkg_obj.proc_macro()` calls, Cargo feature options through dependency variables, package-specific `meson/meson.build` extension hooks, and `build_def_files` for reconfiguration when manifests or lockfiles change.

## Risks

Cargo feature unification is approximated in a Meson subproject world where first configuration wins; the generated feature checks catch some mismatches but require users or projects to set options manually. `cfg` evaluation can under-model repeated cfg keys. `build.rs` is intentionally unsupported, so crates needing arbitrary build scripts require Meson ports or `meson/meson.build` replacements. Git directory naming, Cargo.lock resolution, path dependencies under `subprojects`, and multiple ABIs can all produce subtle dependency-name or subproject-name mismatches. `PackageState.get_rustc_args()` assumes `cfg` is prepared.

## Test and Build Signals

Signals include Cargo workspace conversion tests, feature propagation tests, optional dependency tests, target cfg dependency tests, crates.io and git lockfile wrap generation, proc-macro/build-machine behavior, C ABI versus Rust ABI outputs, downloaded warning-level defaults, and reconfigure triggers when `Cargo.toml` or `Cargo.lock` changes. Real crate smoke builds should verify generated dependencies expose `features` and version variables correctly.
