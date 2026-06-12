# Research: sources/meson/mesonbuild/modules/wayland.py

## Purpose

This file implements Meson's `wayland` extension module. It wraps `wayland-scanner` custom target generation and lookup of XML protocol files installed by `wayland-protocols`.

## Important APIs/Data Structures

- `WaylandModule`: extension module exposing `scan_xml` and `find_protocol`.
- `ScanXML`: keyword shape for `public`, `client`, `server`, and `include_core_only`.
- `FindProtocol`: keyword shape for protocol `state` (`stable`, `staging`, `unstable`) and optional `version`.
- Cached fields: `protocols_dep`, `pkgdatadir`, and `scanner_bin`.

## Control Flow

`scan_xml()` lazily finds `wayland-scanner`, requiring a version matching the host `wayland-client` dependency. It chooses public or private code generation, validates that at least one of client/server headers is requested, converts inputs to Meson file objects, and for each XML file creates one protocol C `CustomTarget` plus one header `CustomTarget` per requested side. Header commands optionally append `--include-core-only`.

`find_protocol()` validates stable/staging/unstable version rules, lazily obtains `wayland-protocols`, reads its `pkgdatadir`, constructs the expected XML filename and path, verifies existence, and returns an absolute `File`.

## Dependencies

The module depends on `wayland-client`, `wayland-scanner`, and `wayland-protocols` at configure/build time. Internally it uses Meson's dependency lookup, tool lookup, `CustomTarget`, `File`, typed kwarg decorators, feature gating, and filesystem existence checks.

## Integration Points

Projects use this through `import('wayland')`. `find_protocol()` supplies XML files to `scan_xml()` or custom workflows. `scan_xml()` outputs generated C and header targets that can be added to libraries or executables implementing Wayland protocols.

## Risks

The scanner is found for the build machine but pinned to the host library dependency version, so cross-build environments need correct tool/dependency separation. `find_protocol()` relies on the installed `wayland-protocols` directory layout and local filesystem presence. Invalid combinations such as staging/unstable without a version or no requested client/server side raise immediate Meson exceptions.

## Test/Build Signals

Signals include tests that command lines match expected `wayland-scanner` modes, versioned protocol path construction works for stable/staging/unstable states, stable versions trigger the documented feature warning, missing protocol XMLs fail clearly, and generated custom targets are accepted as target sources.
