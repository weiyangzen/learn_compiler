# Research: sources/meson/mesonbuild/munstable_coredata.py

## Purpose

This file implements a debugging command that dumps Meson's internal unstable coredata cache for a build directory. It is explicitly not a stable machine-readable interface; the output is for developers inspecting cached compilers, dependencies, backend-specific GUIDs, configuration files, and other coredata fields.

## Important APIs/Data Structures

- `add_arguments()` adds `--all` and an optional `builddir` argument.
- `dump_compilers()` prints compiler IDs, command lines, full versions, and detected versions.
- `dump_guids()` prints backend GUID mappings.
- `run()` validates the build directory, loads coredata, decides backend-specific visibility, and prints known fields with special formatting.
- The command inspects `coredata.__dict__`, `coredata.optstore`, `MachineChoice`, dependency cache entries, and `OptionKey('backend')`.

## Control Flow

`run()` computes `builddir/meson-private` and returns an error if it is not a Meson build directory. It prints a warning that the dump is unstable, loads coredata with `cdata.load()`, and reads the configured backend from the option store.

It then iterates over sorted coredata attributes. Public option dictionaries are skipped in favor of `meson configure`. Visual Studio and Xcode GUIDs are printed only when relevant unless `--all` is set. Compiler caches are grouped by machine. Dependency caches are grouped by machine and display compile args, link args, sources, and version. Unknown fields are pretty-printed generically.

## Dependencies

The file depends on `mesonbuild.coredata` for loading cached state, `MachineChoice` for host/build grouping, `OptionKey` for backend lookup, and standard `os.path`, `pprint`, and `textwrap` modules.

## Integration Points

This module is an internal CLI/debug endpoint. It reads the same `meson-private` coredata used by setup, configure, and backend regeneration. It complements `meson configure` by exposing internal fields that are intentionally not part of the stable configure/introspection interfaces.

## Risks

- Output depends directly on private object fields and may break whenever coredata internals change.
- The dependency key formatting assumes a tuple shape and uses `dep_key[0][1]`.
- Backend filtering can hide data unless `--all` is used, which may confuse debugging across Visual Studio/Xcode/Ninja.
- Loading stale or version-mismatched coredata can raise from `cdata.load()`.

## Test/Build Signals

Useful signals are invoking the command against fresh Ninja, Visual Studio, and Xcode build directories; checking `--all`; verifying compiler and dependency cache output after a configured project with native and cross machines; and confirming non-build directories return status `1` with the expected message.
