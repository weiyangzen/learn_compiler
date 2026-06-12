# Research: sources/meson/mesonbuild/dependencies/dub.py

## Purpose

`dub.py` implements Meson's DUB dependency backend. It lets D projects consume libraries described by the D package manager by running `dub describe`, locating compatible cached static artifacts, and translating DUB build settings into Meson compile and link arguments.

## Important APIs/Data Structures

- `DubDescriptionSource` distinguishes descriptions obtained from the current DUB project from descriptions of an external package.
- `DubDependency` is an `ExternalDependency` subclass with class-level caching of the `dub` executable and cache directory state.
- TypedDict declarations document the subset of `dub describe` JSON used by Meson: packages, targets, build settings, and cache artifact paths.
- `_ID_MAP` maps Meson D compiler IDs (`dmd`, `gcc`, `llvm`) to DUB compiler IDs (`dmd`, `gdc`, `ldc`).
- `_get_dub_description()`, `_find_target_in_cache()`, `_cache_entries()`, and `_get_comp_versions_to_find()` implement description retrieval and artifact matching.

## Control Flow

Construction forces `language='d'`, retrieves the active D compiler, locates `dub` once per process, and classifies the DUB version. Versions up to 1.31.1 require manual cache searches, versions 1.35.0 and newer can use `cacheArtifactPath`, and intermediate versions are rejected because Meson cannot reliably find artifacts.

Meson maps its buildtype to a DUB build type, calls `dub describe` first for the local project and then for the requested package, and builds a suggested `dub build --deep` or helper command for error messages. It then validates that the requested package is active, version-compatible, and a supported static-library target.

The main package target is found before link dependencies because link order matters. For older DUB caches, `_find_target_in_cache()` scans `.dub/build` directory names for configuration, platform, architecture, compiler, compiler version, and build type markers. Newer DUB descriptions return a direct `cacheArtifactPath`. After library paths are collected, DUB `dflags`, import paths, string import paths, version flags, source-file libraries, linker flags, and `libs` entries are converted to Meson arguments. Non-Windows `libs` are first tried through pkg-config, Windows known system libraries become `.lib` names, and remaining items fall back to `-l<name>`.

## Dependencies

The module depends on Meson's D compiler abstraction and `d_feature_args`, `ExternalProgram`, `Popen_safe`, version comparison helpers, pkg-config dependency resolution for secondary native libraries, buildtype options, and DUB's JSON schema. It uses the source directory as the working directory for `dub describe`.

## Integration Points

`DubDependency` is a dependency backend selected by Meson's dependency detection layer for D projects. It consumes compiler information from coredata and produces `compile_args`, `link_args`, `raw_link_args`, `version`, and `is_found` like other dependencies. Error messages include runnable DUB build commands so users can populate the cache before rerunning Meson.

## Risks

The implementation only supports static DUB libraries and rejects source-library targets even though they can carry useful import settings. Older cache matching relies on directory-name substrings, so unusual DUB cache layouts or compiler-version naming can cause false negatives. Multiple version constraints for external raw DUB packages are unsupported. `os.name != 'nt'` is used for pkg-config probing while other decisions use Meson machine state, which can matter for cross or MSYS-like environments. Link order is critical and depends on DUB's `linkDependencies` ordering.

## Test/Build Signals

Signals include DUB lookup with absent, incompatible, old-cache, and new-cache DUB versions; static library detection for DMD, LDC, and GDC; buildtype mismatch warnings; pkg-config expansion of secondary `libs`; Windows system library handling; and error output suggesting the correct `dub build` command. Build tests should verify compile flags for imports, string imports, version identifiers, main source files, and link ordering.
