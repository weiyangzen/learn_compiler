# Research: sources/rustup/src/toolchain/distributable.rs

## Purpose

This file specializes `Toolchain` for official, manifest-backed Rust distributions. It installs official toolchains, manages components and targets through manifests, provides fallback cargo commands, fetches dist manifests, reports versions, and creates precise diagnostics for missing binaries or components.

## Important APIs/Data Structures

- `DistributableToolchain<'a>` wraps a `Toolchain<'a>` plus its resolved `ToolchainDesc`.
- `install` runs `InstallMethod::Dist` and reopens the installed toolchain.
- `from_partial` resolves a partial descriptor through config state.
- `add_components` validates requested components against the installed manifest and updates the manifestation.
- `components` and `components_exist` query `ComponentStatus` information.
- `create_fallback_command` builds a cargo command from this official toolchain for a custom primary toolchain.
- `get_manifestation`, `get_manifest`, `guess_v1_manifest`, `fetch_dist_manifest`, and `show_version` expose manifest-backed state.
- `remove_component` validates removal and applies manifest changes.
- `recursion_error` maps missing binaries to component-oriented diagnostics.

## Control Flow

Component addition loads the current `Manifestation` and `Manifest`, renames components if needed, checks exact and wildcard component availability in the host `rust` package, and produces either validated changes or specific unknown/unavailable target errors. It then calls `Manifestation::update` with explicit additions.

Removal performs the inverse: load config and manifest, rename if needed, verify the component is installed directly or through wildcard form, generate suggestions for misspellings or wrong targets, and update with `remove_components`.

`components_exist` optimizes empty checks, tolerates v1 installs by guessing v1 layout when no manifest exists, then checks installed component and target statuses. `recursion_error` uses `component_for_bin` and current component statuses to decide whether to say the provider component is unavailable, installed but not applicable, installable with a command suggestion, or unknown.

## Dependencies

The module depends on config (`Cfg`, `ActiveSource`), dist descriptors and manifest/manifestation APIs, download configuration, install methods/statuses, platform lookup via `platforms`, string distance via `strsim`, and error types including `UnknownComponentInfo`.

## Integration Points

`Toolchain::from_local` and CLI install/update paths call `install` or `new`. `Toolchain::maybe_do_cargo_fallback` calls `create_fallback_command`. Component and target CLI commands call `add_components`, `remove_component`, `components`, and `components_exist`. Update/check code can use `fetch_dist_manifest` and `show_version`.

## Risks

Manifest absence is ambiguous between old v1 installs and corrupted v2 installs; `guess_v1_manifest` controls that diagnostic boundary. Component suggestions use a small edit distance threshold and can become misleading if component naming changes. Fallback cargo on Windows copies/hard-links cargo into a separate fallback directory to avoid wrong rustc resolution; that behavior is fragile but deliberate. Wildcard components must be handled consistently for target-independent packages like `rust-src`.

## Test/Build Signals

Signals include component add/remove/list tests, unavailable component tests, RLS rename tests, target add/list tests, cargo fallback tests, v1 compatibility tests, and missing binary diagnostics. Snapshot changes around suggestions, unavailable targets, or `rustup component add` help text point to this file.
