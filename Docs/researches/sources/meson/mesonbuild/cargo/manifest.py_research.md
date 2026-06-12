# Research: sources/meson/mesonbuild/cargo/manifest.py

## Purpose

`manifest.py` normalizes raw Cargo manifest and lockfile dictionaries into Meson-friendly dataclasses. It fills Cargo defaults, handles workspace inheritance, discovers implicit targets, converts dependency/version metadata, and exposes package, workspace, lint, system-dependency, and lockfile models used by the Cargo interpreter.

## Important APIs and Data Structures

- `fixup_meson_varname()` converts Cargo names with dashes into Meson/Rust-safe underscores.
- Conversion helpers `DefaultValue`, `MergeValue`, `ConvertValue`, `DictMergeValue`, and `_raw_to_dataclass()` implement inheritance, key fixups, defaulting, recursive conversion, merging, and unexpected-key warnings.
- Dataclasses include `Package`, `SystemDependency`, `Dependency`, `BuildTarget`, `Library`, `Binary`, `Test`, `Benchmark`, `Example`, `Lint`, `Manifest`, `Workspace`, `CargoLockPackage`, and `CargoLock`.
- Lazy properties compute package API versions, Meson version constraints, system dependencies, lockfile package indexes, and lockfile-derived subproject names.

## Control Flow

Raw TOML dictionaries enter through `Manifest.from_raw()` or `Workspace.from_raw()`. `_raw_to_dataclass()` maps Cargo keys to dataclass fields, pulls field-level or whole-section values from a workspace, applies converters, emits warnings for unknown keys, and sets converter defaults. Package conversion sets Cargo defaults such as edition and auto target discovery flags. Manifest conversion discovers `src/lib.rs`, `src/main.rs`, and `src/bin/*.rs` when auto-discovery is enabled, converts dependency tables, target-specific dependency tables, lints, features, and explicit target arrays.

Dependency conversion supports string and table forms, workspace inheritance, merged features, path rebasing from workspace dependency paths to member paths, and API extraction from Meson-compatible constraints. Workspace conversion records inheritable package/dependency/lint settings, normalizes member paths, handles root packages, and computes default members. Cargo.lock conversion normalizes lock packages and indexes versions newest-first.

## Dependencies

The module depends on `os`, `collections`, `dataclasses`, `PurePath`, Meson's `MesonException`, `Version`, `lazy_property`, logging, and `cargo.version`. Type-only dependencies include `cargo.raw` and wrap `PackageDefinition`.

## Integration Points

`cargo/interpreter.py` consumes `Manifest`, `Workspace`, `Dependency`, `CargoLock`, and target dataclasses for all Cargo-to-Meson generation. `cargo/raw.py` defines the input shape; `cargo/toml.py` provides the raw dictionaries. System dependency metadata is translated into check-cfg values and can guide Meson dependency handling through package-specific hooks.

## Risks

Cargo manifests evolve quickly; unsupported keys are only warned about, so builds may proceed with missing semantics. Workspace inheritance is subtle, especially field-level `workspace = true`, merged dependency features, and path rebasing. Auto target discovery can conflict with explicit target definitions. The dependency `api` property can fail when constraints imply multiple minimum APIs. `system-deps` support is partial and stores feature overrides as raw dictionaries.

## Test and Build Signals

Tests should cover workspace inheritance, root and virtual workspaces, implicit library/binary discovery, explicit target defaults, duplicate bin detection, dependency string/table/workspace forms, optional/default features, lints including `unexpected_cfgs`, system-deps metadata, and lockfile sorting. Build signals include warning coverage for unknown Cargo keys and stable conversion of Cargo version requirements into Meson constraints.
