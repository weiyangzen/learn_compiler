# Research: sources/meson/mesonbuild/cargo/version.py

## Purpose

`version.py` converts Cargo version semantics into Meson-compatible API names and version constraints. It is used for dependency names, lockfile resolution, and Meson `dependency(version:)` arguments.

## Important APIs and Data Structures

- `api(version)` derives Cargo API compatibility: `x.y.z` maps to `x` for nonzero major, `0.x.y` maps to `0.x`, and `0.0.x` maps to `0`.
- `convert(cargo_ver)` translates Cargo requirement strings into a list of Meson version comparison strings.

## Control Flow

`convert()` trims the requirement, splits comma-separated constraints, and handles each constraint form. Comparison requirements are passed through, except `<=` may be converted to an exclusive upper bound for one- or two-component versions. Tilde requirements produce lower and upper bounds. Wildcards produce broad lower/upper bounds. Caret and bare requirements compute the first nonzero component as the compatibility boundary, producing a minimum when appropriate and an exclusive maximum.

## Dependencies

The module depends only on Python typing. It does not parse full semantic version objects and performs string/integer manipulation directly.

## Integration Points

`manifest.Package.api`, `manifest.Dependency.meson_version`, `manifest.Dependency.api`, `CargoLockPackage.api`, `CargoLockPackage.subproject`, and `interpreter.resolve_package()` all rely on this module. Dependency names such as `crate-1-rs` or `crate-0.3-rs` derive from `api()`.

## Risks

Cargo version syntax is rich; this converter covers common comparison, tilde, wildcard, caret, and bare requirements but does not model every semver nuance such as prerelease/build metadata behavior. The implementation assumes numeric components where it increments bounds. Incorrect API extraction can select wrong wrap names or reject dependencies with multiple possible minimum APIs.

## Test and Build Signals

Tests should cover nonzero-major, `0.x`, and `0.0.x` API derivation; bare/caret requirements; tilde requirements; wildcards; comma-separated constraints; and `<=` boundary conversion. Integration signals include correct Cargo.lock package selection and generated Meson dependency version arrays.
