# Research: sources/meson/unittests/cargotests.py

## Purpose

`cargotests.py` verifies Meson's Cargo support at the parser and data-model level. It checks conversion of Cargo version requirements into Meson dependency constraints, lexing/parsing/evaluation of Cargo `cfg(...)` expressions, conversion of `Cargo.lock` packages into Meson wrap metadata, and parsing of representative `Cargo.toml` manifests into package, dependency, target, lint, system-dependency, workspace, and feature structures.

## Important APIs/Data Structures

- `CargoVersionTest`: exercises `mesonbuild.cargo.version.convert()`.
- `CargoCfgTest`: exercises `cfg.lexer()`, `cfg.parse()`, `cfg.eval_cfg()`, `TokenType`, and IR node classes such as `Identifier`, `String`, `Equal`, `Any`, `All`, and `Not`.
- `CargoLockTest`: exercises `load_cargo_lock()` and the resulting lockfile object's `wraps` mapping.
- `CargoTomlTest`: contains embedded TOML fixtures and validates `Workspace.from_raw()`, `Manifest.from_raw()`, `Package.from_raw()`, `Dependency.from_raw()`, `Lint`, `Manifest`, `Package`, and `Workspace` behavior.
- Embedded manifest fixtures: `CARGO_TOML_1`, `CARGO_TOML_2`, `CARGO_TOML_3`, and `CARGO_TOML_WS` represent a full application crate, a system-deps crate, a proc-macro crate, and a workspace root.

## Control Flow

The version tests iterate table-driven Cargo requirement strings and compare the returned Meson constraints. The `cfg` tests separately validate token streams, parsed IR equality, and boolean evaluation against a dictionary of active target configuration values.

The lockfile test creates a temporary `Cargo.lock`, writes registry and git package entries, loads it, and asserts that registry packages become file wraps with crates.io download URLs and checksums while git packages sharing a repository/revision are merged under one git wrap with multiple provided dependencies.

The TOML tests create temporary `Cargo.toml` files from embedded strings, load them through `load_toml()`, then construct higher-level manifest/workspace objects. Each test focuses on one surface: workspace lints, workspace package inheritance, workspace dependency inheritance and feature merging, package metadata, lint ordering and rustc argument conversion, regular and dev dependency normalization, proc-macro lib target defaults, test target defaults, system-deps metadata, and default feature handling.

## Dependencies

The file uses only standard unittest, tempfile, os, textwrap, and typing helpers plus Meson Cargo modules. It depends on `mesonbuild.cargo.cfg`, `mesonbuild.cargo.interpreter.load_cargo_lock`, `mesonbuild.cargo.manifest` data classes, `mesonbuild.cargo.toml.load_toml`, and `mesonbuild.cargo.version.convert`.

## Integration Points

These tests define the expected contract between Cargo metadata and Meson's internal Rust/subproject integration. Version conversion drives Meson dependency constraints and API suffixes. `Cargo.lock` wrap generation integrates Cargo dependencies with Meson's subproject wrap machinery. Manifest parsing feeds Meson's Rust target generation, lint argument generation, system dependency resolution, feature propagation, and workspace inheritance behavior.

## Risks

The table-driven expectations encode specific Cargo compatibility semantics, especially for `0.x` versions, wildcard ranges, tilde/caret ranges, and inclusive upper bounds. Changes in Cargo semantics or Meson's chosen approximation could require many coordinated updates. The lockfile test assumes exact naming conventions for generated wraps and provided dependencies. TOML fixture coverage is broad but still fixture-bound; uncommon Cargo fields or newer workspace inheritance behavior may be untested. The tests use temporary files but no actual Cargo invocation, so they validate parser/model behavior rather than end-to-end Rust builds.

## Test/Build Signals

Primary signals are unittest assertions on normalized values: Meson version constraint lists, token tuples, parsed IR objects, boolean cfg evaluation results, wrap type/URL/hash/revision/provided dependency data, manifest package fields, dependency API/version/features, lint levels/priorities/check-cfg values, target defaults, and system-dependency metadata. No backend build is run from this file.
