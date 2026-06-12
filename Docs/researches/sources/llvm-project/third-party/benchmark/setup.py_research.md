# Research: sources/llvm-project/third-party/benchmark/setup.py

## Purpose
Implements the Python package extension build for `google_benchmark` by delegating native compilation to Bazel and copying the produced shared library into setuptools' expected extension path.

## Important APIs/Data Structures
Defines `PYTHON_INCLUDE_PATH_PLACEHOLDER`, platform booleans, context manager `temp_fill_include_path`, `BazelExtension`, and `BuildBazelExtension`. `setuptools.setup` registers `BuildBazelExtension` and a `BazelExtension` named `google_benchmark._benchmark`.

## Control Flow
`build_ext.run` iterates extensions, calls `bazel_build`, then invokes the base implementation and finally shuts down Bazel. `bazel_build` temporarily patches `WORKSPACE` with the current Python include path, constructs platform-specific Bazel arguments, runs `bazel build`, computes the generated shared-library path, and copies it into the Python extension destination.

## Dependencies
Depends on Python `setuptools`, `sysconfig`, `platform`, `shutil`, `Path`, and an available `bazel` executable. It assumes the Bazel target `//bindings/python/google_benchmark:_benchmark` exists and honors C++17 compiler options.

## Integration Points
This file is driven by `pyproject.toml`'s setuptools backend. It bridges Python packaging to Bazel workspace configuration and produces the native `_benchmark` module consumed by the Python package under `bindings/python`.

## Risks
The temporary in-place modification of `WORKSPACE` must always be reverted; interruption during build could leave the placeholder replaced. Cross-compilation logic is macOS-specific and depends on `ARCHFLAGS`. Windows linking depends on `self.library_dirs` containing Python library directories. The shared-library suffix is simplified to `.dll` or `.so`, which may need care on some Python/platform combinations.

## Test/Build Signals
Signals include successful `python -m build`, Bazel target build completion, copied extension at `get_ext_fullpath`, correct wheel tags on Windows/macOS/Linux, and post-build `import google_benchmark._benchmark`.
