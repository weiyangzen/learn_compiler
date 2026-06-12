# Research: sources/meson/mesonbuild/modules/pkgconfig.py

## Purpose
This module implements Meson's `pkgconfig` extension module. It generates installed and uninstalled `.pc` files, computes public/private libraries and requirements, emits Cflags/Libs fields, and updates the development environment so generated uninstalled pkg-config files can be consumed during the same build.

## Important APIs/Data Structures
`PkgConfigModule` exposes `generate()`. `DependenciesHelper` normalizes libraries, requirements, compile flags, version requirements, link-whole handling, and uninstalled include dirs. `MetaData` maps generated library target IDs to pkg-config file metadata for later `Requires` conversion. `_metadata` is class-level across imports. `GenerateKw` defines all kwargs including libraries, requirements, variables, data-only mode, D module versions, relocatable paths, and private cflags.

## Control Flow
`generate()` derives defaults from an optional main library or requires explicit `name` and `description`. It validates `dataonly`, subdirs, reserved variables, and install location. `DependenciesHelper` processes public/private libraries and requirements, recursively adds dependencies, records version constraints, handles generated-pc metadata, and removes duplicates while preserving important order. `_generate_pkgconfig_file()` writes the installed `.pc` file into Meson's scratch dir and a matching uninstalled file into `meson-uninstalled`, calculating builtin variables, relocatable prefixes, escaped paths, `Requires`, `Libs`, `Cflags`, and private fields. Finally, `generate()` returns install data for the installed `.pc`, updates metadata for target-to-pc mapping, and creates an uninstalled pkg-config environment if needed.

## Dependencies
The module depends on Meson build target classes, dependency classes, pkg-config dependency/interface helpers, option handling, logging, typed decorators, and path utilities. It consumes `PkgConfigDependency`, `InternalDependency`, external dependencies, static/shared/custom targets, D compiler feature args, and builtin directory options.

## Integration Points
Generated `.pc` install data is tagged `devel`. The uninstalled `.pc` file is placed under the build tree and exposed through `PkgConfigInterface.get_env(..., uninstalled=True)` via `postconf_hook()`. Generated library metadata lets later `pkgconfig.generate()` calls convert Meson library objects into `Requires` references. `OptionString` is preserved for install-plan variable names.

## Risks
The generated metadata and dependency de-duplication encode compatibility behavior that is easy to regress. `_check_generated_pc_deprecation()` appears to test for membership and then immediately index metadata in the same branch, which would be risky if reached with a missing key. String library flags are intentionally not always de-duplicated to preserve ordered flag pairs, so duplicate behavior can surprise callers. Relocatable mode rejects pkg-config roots outside prefix. Data-only mode blocks most library/cflag kwargs and changes install defaults.

## Test/Build Signals
Signals include exact installed and uninstalled `.pc` file contents, deprecation/new-feature warnings, environment updates, and correct install data paths on Linux, FreeBSD, and Haiku. Tests should cover main library defaults, no-main-library validation, public/private dependency recursion, generated `.pc` requirements, version constraints, custom install dirs, link-whole targets, data-only files, relocatable prefixes, variables escaping, and D module versions.
