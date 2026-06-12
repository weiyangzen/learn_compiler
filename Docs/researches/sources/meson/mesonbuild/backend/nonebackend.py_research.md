# Research: sources/meson/mesonbuild/backend/nonebackend.py

## Purpose

`nonebackend.py` implements Meson's `none` backend. This backend intentionally does not generate compilation or target build rules. It exists for install-only projects or configurations where Meson should still serialize tests and install data, but no build targets are expected.

The file is deliberately small: it subclasses the shared `Backend` base class, validates that no unsupported generation mode or target graph is present, logs that a simple install-only backend is being generated, then writes the normal test and install metadata files through inherited backend helpers.

## Important APIs/Data Structures

- `NoneBackend` is the only class in the file and extends `.backends.Backend`.
- `name = 'none'` registers the backend identity used by backend selection.
- `generate(capture=False, vslite_ctx=None)` is the only method. It is the backend entry point called by Meson's generation flow.
- `self.build.get_targets()` is used as a guard. Any configured target is treated as an internal bug for this backend because earlier validation should have rejected it.
- `self.serialize_tests()` and `self.create_install_data_files()` are inherited backend operations that write test and install metadata without creating a native build file.
- `MesonBugException` is used for impossible or unsupported internal call patterns rather than user-facing configuration mistakes.

## Control Flow

`generate()` first rejects `capture=True`. The `none` backend has no compiler command stream to capture for IDE integration, so receiving this flag indicates an unexpected caller path.

It then rejects a non-empty `vslite_ctx`. Visual Studio Lite integration is not meaningful for an install-only backend and should not be routed here.

Next it checks `self.build.get_targets()`. If the build model contains any target, the backend raises `MesonBugException` because the `none` backend cannot emit target rules and the invalid setup should have failed before backend generation.

If all guards pass, the backend logs `Generating simple install-only backend`, serializes tests, and creates install data files. There is no generated `build.ninja`, project file, makefile, or target graph.

## Dependencies

The file imports `typing` only for the optional `vslite_ctx` type annotation. It imports `Backend` from the sibling backend module, `mlog` for status logging, and `MesonBugException` from `mesonlib` for invariant failures.

Runtime behavior depends on inherited `Backend` state and methods, especially `self.build`, `serialize_tests()`, and `create_install_data_files()`. It does not directly invoke compilers, linkers, tool detection, filesystem graph generation, or target serialization logic.

## Integration Points

The primary integration point is Meson's backend selection using `NoneBackend.name`. Once selected, Meson's normal generation dispatcher can call `generate()` with the same signature used by other backends.

The backend integrates with Meson's test and install subsystems by producing their serialized data through inherited helpers. This means commands that consume Meson install data or test data can still work for projects that have no build targets.

It also integrates with Meson's invariant checking. Rather than silently ignoring targets or unsupported capture contexts, it raises `MesonBugException` to signal that another layer misrouted the build configuration.

## Risks

The main risk is accidentally allowing target-containing projects through. Because this backend emits no native build rules, silently accepting targets would create a configured build directory that cannot build the declared outputs.

Another risk is caller drift. If shared backend generation starts passing `capture` or `vslite_ctx` more broadly, this backend intentionally fails fast until the new path is either proven irrelevant or implemented.

Because the backend relies on inherited serialization helpers, changes in install or test metadata formats must continue to work without assuming the presence of a native build file.

## Test/Build Signals

A good test signal is configuring a project that has install data and no build targets with `--backend=none`, then verifying that generation logs the install-only backend message and writes the expected Meson install/test metadata.

Negative tests should verify that target-containing projects cannot successfully generate with this backend and that unexpected `capture=True` or `vslite_ctx` calls raise `MesonBugException`.

Build signals are intentionally minimal: there should be no compiler, linker, Ninja, Visual Studio, or Xcode invocation. The meaningful outputs are serialized tests and install data, plus a clean failure if the build model contains targets.
