# Research: sources/meson/mesonbuild/modules/fs.py

## Purpose

`fs.py` implements Meson's filesystem helper module. It exposes path inspection, file metadata, hashing, reading, copying, path conversion, and relative-path utilities to `meson.build` scripts while enforcing Meson's source/build tree safety rules for sensitive operations.

## Important APIs and Data Structures

- `FSModule` extends `ExtensionModule` and registers methods such as `exists`, `is_file`, `is_dir`, `hash`, `size`, `read`, `copyfile`, `relative_to`, `replace_suffix`, `parent`, `name`, `stem`, and `suffix`.
- `_absolute_dir()` converts strings or `File` objects into absolute paths without resolving symlinks.
- `_resolve_dir()` resolves symlinks where possible.
- `_obj_to_pathstr()` normalizes strings, `File`, `BuildTarget`, `CustomTarget`, and `CustomTargetIndex` objects for path string operations while emitting feature notices.
- TypedDicts define `read(encoding:)` and `copyfile()` keyword shapes.

## Control Flow

Simple query methods normalize input paths relative to the current source subdir and return path or metadata results. `is_absolute()` implements custom Windows absolute-path handling to avoid older Python behavior. `hash()` verifies the target is a file, constructs the requested hashlib algorithm, reads bytes, and returns the digest. `size()` returns file size after file validation. `is_samepath()` resolves both paths, checks existence, and uses `os.path.samefile()` defensively.

`read()` only accepts source-tree files, rejects built `File` objects and paths inside the build tree, decodes with the requested encoding, registers the file as a build definition dependency, and returns text. `copyfile()` creates a build-time `CustomTarget` using Meson's internal copy command, validates install arguments and destination basename safety, and returns a `ModuleReturnValue`. `relative_to()` converts source or target objects to absolute paths and uses Meson's `relpath()`.

## Dependencies

The module depends on Meson build target classes, interpreter source conversion and build-definition registration, type-checking keyword definitions, feature tracking, `mesonlib` path helpers, `mlog`, `hashlib`, and standard path APIs.

## Integration Points

It is imported as `import('fs')` by build definitions. `read()` affects reconfiguration by adding build definition files. `copyfile()` adds generated build targets and optional install data. Target-aware path helpers integrate with backend target filename resolution.

## Risks

Many methods operate during configure and therefore observe the current filesystem, not future build outputs. `exists`, `is_file`, and `is_dir` resolve symlinks, while `is_symlink` intentionally does not, so behavior differs by method. `read()` allows only source inputs and forbids build-tree reads to avoid dependency loops. `copyfile()` forbids destination path separators, requiring `build_subdir` for placement. Hash algorithm availability depends on Python/OpenSSL support.

## Test and Build Signals

Tests should cover string and `File` inputs, symlink behavior, Windows absolute path cases, unavailable hash algorithms, missing file diagnostics, build-tree rejection in `read()`, encoding errors, reconfigure-on-read behavior, `copyfile()` install validation and build output placement, and target-object path functions added in newer Meson versions.
