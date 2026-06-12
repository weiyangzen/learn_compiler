# Research: sources/meson/mesonbuild/mintro.py

## Purpose

`mintro.py` implements Meson's JSON introspection interface for IDEs, tools, and users. It can read already-generated `meson-info/intro-*.json` files from a build directory, perform limited source-tree introspection when invoked on `meson.build`, and generate or update introspection files during configure.

## Important APIs and Data Structures

- `IntroCommand` maps an introspection kind to a description plus either a build-data implementation (`func`) or source-only implementation (`no_bd`).
- `INTRO_TYPES` is the central registry for `ast`, `targets`, `dependencies`, `buildoptions`, `tests`, `projectinfo`, and other JSON outputs.
- `IntrospectionEncoder` serializes `UnknownValue` as `"unknown"`.
- `list_*` functions produce the individual JSON payloads: targets, install data, build options, dependencies, tests, machines, compilers, and project metadata.
- `updated_introspection_files` records which introspection files were rewritten so `meson-info.json` can mark update status.

## Control Flow

`add_arguments()` creates one command-line flag per `INTRO_TYPES` entry plus output-format switches. `run()` has two major paths. When the argument points at a `meson.build` file, it redirects normal Meson stdout to stderr, analyzes the source through `IntrospectionInterpreter`, and runs only commands with `no_bd`. Otherwise it loads `meson-info.json`, checks the introspection version range, loads requested `intro-*.json` files from the build directory, and prints either a single JSON value or a dictionary keyed by introspection kind.

During configure, `generate_introspection_file()` invokes every `IntroCommand.func`, writes `intro-<kind>.json` atomically through `write_intro_info()`, and later `write_meson_info_file()` writes the top-level metadata file with Meson version, directories, introspection version, update flags, and any configure errors.

## Dependencies

The module depends heavily on `build`, `environment`, `coredata`, `options`, `mesonlib`, backend introspection, and AST visitors. It expects backend objects to provide install data, target source introspection, and test serialization. It also relies on `OptionKey` semantics and Meson dependency/source object APIs to normalize structured sources.

## Integration Points

It integrates with the `meson introspect` command, with backend configure output generation, and with external tools that consume `meson-info/*.json`. Source-mode introspection integrates with `IntrospectionInterpreter` and AST printers. Build-mode introspection integrates with `Build`, `CoreData`, and backend-generated artifacts.

## Risks

The JSON schema is user-facing, so field names and shapes are compatibility-sensitive. Several functions flatten Meson-internal objects into JSON and can break if target, dependency, option, or install-data object contracts change. `list_deps()` only scans host dependencies and deduplicates by dependency name, which can hide variant information. Atomic writes use a shared `tmp_dump.json` path per info directory, so concurrent writers would be unsafe. Source-only mode is explicitly partial and has subproject limitations.

## Test and Build Signals

Useful signals include `meson introspect --all <builddir>`, targeted `--targets`, `--dependencies`, and `--buildoptions` checks, and configure-time verification that `meson-info.json` references generated files with matching version metadata. Tests should cover both build-directory mode and source-file mode, plus JSON stability for install plans, target dependency fields, option sections, and unknown values.
