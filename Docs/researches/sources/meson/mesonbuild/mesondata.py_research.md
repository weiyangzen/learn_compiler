# Research: sources/meson/mesonbuild/mesondata.py

## purpose

`mesondata.py` provides a tiny resource helper for Meson-packaged data files. It locates text resources inside the `mesonbuild` package and materializes them into a build's private scratch directory when direct filesystem access is not available.

## important APIs/data structures

- `DataFile(path)` stores a `PurePosixPath` package-relative resource path.
- `write_once(path)` writes the packaged resource text to a destination only if the destination does not already exist.
- `write_to_private(env)` returns a direct resource `Path` when possible, otherwise writes the resource below `env.scratch_dir/data/` and returns that file.

## control flow

`write_to_private()` first asks `importlib.resources.files('mesonbuild') / self.path` for a traversable resource. If the traversable is a real `Path`, it returns it directly. If that API is missing or the resource is not a real path, it creates `data/` under the environment scratch directory, calls `write_once()`, and returns the materialized file. `write_once()` reads package text from the resource package derived from the path parent and writes UTF-8 text.

## dependencies

The module depends on `importlib.resources`, `PurePosixPath`, `Path`, and a type-only `Environment` reference. It uses the standard Python package-resource abstraction to support installed packages and zipapp-like cases.

## integration points

Consumers can pass resource paths for scripts/templates/data bundled in `mesonbuild` and receive a filesystem path usable by backends or external tools. The scratch-dir fallback integrates with Meson's private build state without overwriting existing files.

## risks

`write_once()` does not refresh changed resource content if the destination already exists. It assumes resources are UTF-8 text. The direct `Path` fast path depends on the package being unpacked on disk; otherwise callers get a copied scratch file with only the basename preserved, so different resources with the same basename could collide in the fallback directory.

## test/build signals

Tests should cover direct filesystem resources, fallback materialization, idempotent no-overwrite behavior, UTF-8 content, and collision expectations. Build signals are created files under `meson-private` scratch data and correct resource paths returned to callers.
