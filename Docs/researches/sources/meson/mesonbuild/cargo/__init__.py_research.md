# Research: sources/meson/mesonbuild/cargo/__init__.py

## Purpose

`cargo/__init__.py` is the package-level export surface for Meson's Cargo integration. It centralizes the small set of public symbols that external Meson code should import from `mesonbuild.cargo`.

## Important APIs and Data Structures

- `__all__` exports `Interpreter`, `PackageState`, `TomlImplementationMissing`, and `WorkspaceState`.
- `Interpreter`, `PackageState`, and `WorkspaceState` are re-exported from `cargo.interpreter`.
- `TomlImplementationMissing` is re-exported from `cargo.toml`.

## Control Flow

Importing `mesonbuild.cargo` loads the Cargo interpreter symbols and TOML error class into the package namespace. There is no runtime conversion logic in this file; it only establishes import aliases and the intended public API.

## Dependencies

The file depends on `cargo.interpreter` and `cargo.toml`. Those modules bring in the real Cargo manifest loading, dependency resolution, AST generation, and TOML backend selection logic.

## Integration Points

Other Meson code can use `from mesonbuild.cargo import Interpreter` instead of reaching into submodules. The `__all__` list also documents which parts of the Cargo subsystem are intended to be stable package-level imports.

## Risks

The main risk is API drift: adding, renaming, or removing interpreter classes without updating `__all__` can break importers or hide intended public symbols. Because imports are eager, failures in `interpreter.py` or `toml.py` surface when the package is imported.

## Test and Build Signals

Import smoke tests should confirm `mesonbuild.cargo.Interpreter`, `PackageState`, `WorkspaceState`, and `TomlImplementationMissing` resolve. Packaging tests should ensure the package imports cleanly in environments with available TOML support.
