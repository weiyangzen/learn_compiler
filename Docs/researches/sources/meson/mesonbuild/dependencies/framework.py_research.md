# Research: sources/meson/mesonbuild/dependencies/framework.py

## Purpose

`framework.py` implements lookup for Apple-style framework bundles outside the normal system framework dependency path. It provides `ExtraFrameworkDependency`, which discovers a `.framework` directory, derives compile and link arguments, and exposes the exact framework path.

## Important APIs/Data Structures

- `ExtraFrameworkDependency` is an `ExternalDependency` subclass with type name `extraframeworks`.
- `system_framework_paths` is a class-level cache of compiler-reported framework search paths.
- `detect()` searches provided `paths` or system framework paths for case-insensitive framework bundle matches.
- `_get_framework_path()`, `_get_framework_latest_version()`, and `_get_framework_include_path()` locate bundle roots and usable header directories.

## Control Flow

Construction reads optional `paths`, initializes the base dependency, verifies a C-like compiler is available, and lazily asks the compiler for system framework paths. If the compiler reports that framework use requires clang and the current compiler is unsupported, detection cleanly reports not found.

`detect()` iterates through candidate directories, finds a matching `*.framework` bundle, asks the compiler for framework link arguments with system paths allowed only for compiler-provided system paths, and records link args, framework path, normalized framework name, and compile args. Compile args include `-F<framework_path>` and, when found, `-idirafter<header_dir>` so cross-platform include styles can work with framework layouts.

Header discovery tries `Headers`, `Versions/Current/Headers`, then the highest versioned `Versions/<version>/Headers` path. The latest version is chosen using Meson's `Version` ordering.

## Dependencies

The module depends on Meson's compiler framework search APIs, dependency base classes, `MesonException`, `Version`, logging, and filesystem traversal through `pathlib.Path`.

## Integration Points

`ExtraFrameworkDependency` is used by generic factories and specialized code such as Qt and Python framework detection. Its `framework_path` and `log_info()` output let higher-level detectors add private include paths or display the resolved framework location.

## Risks

Search is case-insensitive but ultimately resets the dependency name to the discovered bundle stem, which may surprise callers expecting the requested spelling. Broken framework bundles without expected header symlinks require fallback version scanning and may still fail include setup. The class-level framework path cache is shared across instances. Non-clang framework support is treated as unavailable based on exception text.

## Test/Build Signals

Signals include discovery in explicit paths, fallback to compiler system framework paths, case-insensitive bundle matching, broken or versioned header layouts, non-clang compiler behavior, and consumers that include framework headers with both `<Framework/Header.h>` and ordinary include styles.
