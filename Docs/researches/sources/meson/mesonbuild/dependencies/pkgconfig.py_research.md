# Research: sources/meson/mesonbuild/dependencies/pkgconfig.py

## Purpose

`pkgconfig.py` implements Meson's pkg-config backend. It finds and validates a pkg-config executable, manages pkg-config environment variables, queries versions/cflags/libs/variables, and converts pkg-config output into Meson dependency arguments with library path normalization and manual library resolution.

## Important APIs/Data Structures

- `PkgConfigInterface` defines the backend interface and caches singleton implementations per machine and extra path set.
- `PkgConfigCLI` implements the interface by running a pkg-config-compatible CLI and caching query results with `lru_cache`.
- `PkgConfigDependency` is an `ExternalDependency` subclass that populates `compile_args`, `link_args`, `raw_link_args`, version, and libtool state from pkg-config output.
- `set_program_override()`, `get_env()`, and `setup_env()` expose pkg-config program/environment setup to other Meson code.
- `_search_libs()` is the core algorithm for converting `-L`, `-l`, `-l:`, direct files, and `.la` files into robust linker arguments.

## Control Flow

`PkgConfigInterface.instance()` normalizes machine choice for non-cross builds, checks the cache, and constructs a `PkgConfigCLI` if needed. The CLI searches explicit overrides and configured defaults, rejects known-broken Strawberry Perl pkg-config, validates `--version`, and logs the executable. Query methods build command-line arguments, optionally enable system cflags/libs, set `PKG_CONFIG_PATH`, `PKG_CONFIG_SYSROOT_DIR`, `PKG_CONFIG_LIBDIR`, and `PKG_CONFIG`, then call the executable.

`PkgConfigDependency.__init__()` obtains an interface, checks module version, and then calls `_set_cargs()` and `_set_libs()`. Compile args come from `--cflags` and are converted from MinGW-style paths on Windows. Link args are computed from two pkg-config calls: one with system library paths allowed for manual resolution and one raw output for consumers that need original `-L -l` style arguments.

`_search_libs()` extracts prefix library paths from raw args, reorders them according to `pkg_config_path`, tracks system paths separately, and iterates all link tokens. It resolves `-l:filename` by direct file search, resolves `-lfoo` through the active C-like compiler when available, preserves D-language `-L-l` and `-L-L` arguments, converts libtool `.la` files to shared library paths, warns for unresolved libraries, and prepends prefix `-L` paths when unresolved `-l` arguments remain.

Variable lookup delegates to pkg-config and falls back to a default value if provided. Empty variable values are disambiguated by querying `--print-variables`.

## Dependencies

The module depends on Meson's environment and option state, machine choice, `ExternalProgram` discovery, subprocess helpers, path utilities, compiler `find_library()`, `EnvironmentVariables`, logging, `OrderedSet`, and filesystem parsing for libtool archive files.

## Integration Points

Many dependency classes subclass `PkgConfigDependency` or use `PkgConfigInterface` for auxiliary discovery. The environment helpers are used by external tooling that must run with the same pkg-config context. `raw_link_args` feeds code paths such as GIR or gtk-doc generation that require `-L`/`-l` rather than resolved file paths.

## Risks

The singleton cache means pkg-config overrides must happen before any lookup. Manual library resolution is complex and can differ from linker behavior, especially with environment-provided paths, non-C-like languages, static linking, and non-GNU linkers. Windows path conversion intentionally avoids ambiguous Unix absolute paths, which can leave unresolved path styles. Libtool `.la` parsing assumes simple quoted fields. `lru_cache` keys include define-variable tuples and must remain hashable.

## Test/Build Signals

Signals include pkg-config executable override timing, missing or broken pkg-config binaries, sysroot and `pkg_config_libdir` environment setup, MinGW path conversion, static and shared library resolution, `-l:` handling, `.la` conversion on Darwin and Unix, unresolved library warnings, variable lookup with empty values, and consumers of `raw_link_args`.
