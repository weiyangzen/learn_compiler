# Research: sources/meson/mesonbuild/cargo/raw.py

## Purpose

`raw.py` defines TypedDict shapes for unnormalized Cargo `Cargo.toml` and `Cargo.lock` data. It documents the accepted raw schema and gives static type checkers a bridge between parsed TOML dictionaries and the normalized dataclasses in `manifest.py`.

## Important APIs and Data Structures

- Literal aliases include `EDITION`, `CRATE_TYPE`, and `LINT_LEVEL`.
- `FromWorkspace` marks values inherited from a Cargo workspace.
- Manifest TypedDicts include `Package`, `Badge`, `Dependency`, `DependencyV`, `_BaseBuildTarget`, `BuildTarget`, `LibTarget`, `Target`, `Lint`, `LintV`, `Workspace`, and `Manifest`.
- Lockfile TypedDicts include `CargoLockPackage` and `CargoLock`.

## Control Flow

There is no runtime control flow beyond class/type definition. Parsed TOML data is cast to these types by callers, then `manifest.py` reads the dictionaries and converts them into dataclasses with defaults and validation.

## Dependencies

The module depends only on Python typing and `typing_extensions` for `Literal`, `TypedDict`, and `Required`.

## Integration Points

`cargo/toml.py` supplies dictionaries whose expected structure is represented here. `cargo/manifest.py` imports these raw types under type checking and uses them as the source type for `from_raw()` methods. `cargo/interpreter.py` also casts loaded lockfiles and manifests to these raw types before normalization.

## Risks

TypedDicts do not validate runtime TOML input. If the raw schema is incomplete or outdated, static checks may miss new Cargo fields and normalization may warn or ignore them. Some Cargo fields are intentionally marked TODO or omitted, such as patch/replace/profile details, so users may expect semantics that the interpreter does not implement.

## Test and Build Signals

Signals are mostly type-check and conversion coverage: mypy/pyright should accept manifest conversion code, and runtime tests should ensure representative Cargo TOML tables fit the declared shapes. Adding support for new Cargo fields should update this file and the corresponding normalization logic together.
