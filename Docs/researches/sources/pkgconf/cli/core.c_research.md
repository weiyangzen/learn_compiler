# Research: sources/pkgconf/cli/core.c

## Purpose
`cli/core.c` contains the main execution engine behind the pkgconf CLI after option parsing. It converts requested output flags into libpkgconf client flags, solves package queries, and dispatches all reporting modes such as cflags, libs, variables, dependency lists, paths, Graphviz digraphs, simulated graphs, licenses, sources, environment output, and fragment trees.

## Important APIs and Data Structures
The central data structure is `pkgconf_cli_state_t`, received from `core.h`; it carries the initialized `pkgconf_client_t`, output flags, render operations, traversal limits, requested variable/filter names, version constraints, and output streams. The file uses a virtual `pkgconf_pkg_t world` as the dependency solution root and `pkgconf_list_t` queues/fragments for package queries and rendered output.

Key internal APIs are `filter_cflags()`, `filter_libs()`, `apply_cflags()`, `apply_libs()`, `apply_variable()`, `apply_env()`, `apply_modversion()`, `apply_requires()`, `apply_requires_private()`, `apply_provides()`, `apply_fragment_tree()`, `apply_license()`, `apply_source()`, `register_builtins()`, and `unveil_search_paths()`. Public entry points are `path_list_to_buffer()`, `pkgconf_cli_run()`, and `pkgconf_cli_state_reset()`.

## Control Flow
`pkgconf_cli_run()` first handles personality dumping and MSVC renderer selection, then maps CLI/environment flags into libpkgconf flags. It configures error output, static/shared graph rules, sysroot/buildroot settings, prefix relocation, cache behavior, and traversal limits. It builds search paths, unveils them, registers virtual built-in `pkg-config` and `pkgconf` packages, preloads files, and handles early global operations such as version compatibility and package listing.

For normal queries, it joins remaining argv into a dependency expression, parses it, applies global version constraints, pushes dependencies to a queue, solves the queue into `world`, locks down unveil access, then dispatches output modes. Metadata modes clear `PKG_CFLAGS` and `PKG_LIBS` to avoid accidental mixed output. The final cflags/libs path accumulates fragments, optionally changes client flags before shared lib output, renders fragments, and frees temporary lists.

## Dependencies
The implementation depends heavily on libpkgconf package resolution, tuple/variable evaluation, fragment filtering/rendering, path relocation, audit/preload, output, license rendering, and personality APIs. It conditionally depends on `renderer-msvc.h` and graph/simulation features when `PKGCONF_LITE` is not defined. It uses `pkgconf_pledge()` and `pkgconf_unveil()` wrappers indirectly through the BSD stubs layer.

## Integration Points
This file is the bridge between `cli/main.c` option parsing and the libpkgconf library. The `pkgconf_client_t.client_data` pointer is expected to be the CLI state so fragment filters and handlers can read `want_flags`. It also installs an unveil handler for later file access, registers built-in virtual packages consumed by clients asking for `pkg-config` or `pkgconf`, and selects alternate fragment render ops for MSVC syntax.

## Risks
Many helpers assume a solved graph where direct dependencies have non-NULL `dep->match`; malformed or partially skipped solutions could expose null dereferences in metadata printers. `register_builtins()` can leak partially allocated packages if `pkgconf_client_preload_one()` fails after allocation. Some apply functions return booleans that the dispatcher does not always check, so output failures can be masked. Environment export validates the prefix as alphanumeric only, which prevents shell metacharacters but may reject expected underscore prefixes.

## Test and Build Signals
Build signals include normal and `PKGCONF_LITE` builds, because digraph, solution, simulate, and MSVC syntax are conditional. Behavioral checks should cover `--cflags`, `--libs`, `--static --libs`, `--pure`, `--variable`, `--env`, `--list-all`, `--path`, `--license`, `--fragment-tree`, `--msvc-syntax`, sysroot-related environment variables, and error redirection modes. Regression tests should include package names with version constraints and `--no-cache` or `--no-provides` interactions.
