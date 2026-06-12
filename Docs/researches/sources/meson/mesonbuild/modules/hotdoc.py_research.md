# Research: sources/meson/mesonbuild/modules/hotdoc.py

## Purpose
This module implements Meson's `hotdoc` extension module for configuring, building, and optionally installing Hotdoc documentation. It wraps the external `hotdoc` executable, converts Meson objects into Hotdoc command-line/configuration inputs, and exposes generated documentation as a custom target.

## Important APIs/Data Structures
`HotDocModule` exposes `has_extensions()` and `generate_doc()`. `HotdocExternalProgram` extends `ExternalProgram` with `run_hotdoc()`. `HotdocTargetBuilder` owns command construction and normalization of kwargs. `HotdocTarget` extends `CustomTarget` with `hotdoc_conf`, `extra_extension_paths`, `extra_assets`, and `subprojects`; `HotdocTargetHolder` exposes `config_path()` to Meson DSL users. `GenerateDocKwargs` documents the known keyword set while `allow_unknown=True` forwards arbitrary Hotdoc flags.

## Control Flow
Module initialization locates `hotdoc`, checks `MIN_HOTDOC_VERSION`, and registers methods. `generate_doc()` warns for deprecated custom targets in `dependencies`, creates a `HotdocTargetBuilder`, and returns the generated target plus optional install script. The builder validates forbidden args, converts `index` and `sitemap` to file objects, resolves theme/include paths, recursively processes dependencies and subprojects, discovers GI extension support, appends extra assets and extension paths, flattens all command items to strings, writes a placeholder config file, invokes `hotdoc conf`, then creates a build target running Meson's internal `hotdoc` wrapper. If installation is enabled, it creates an executable serialisation for installing either devhelp or HTML output.

## Dependencies
The module depends on Meson `build`, `mesonlib`, logging, `CustomTarget`, `CustomTargetIndex`, dependency classes, interpreter holder APIs, `OptionKey`, and the external `hotdoc` program. It also consumes dependency compile flags, include directories, static/shared libraries, other Hotdoc targets, and arbitrary Meson targets.

## Integration Points
`initialize()` registers `HotdocTarget` with `HotdocTargetHolder` so Meson scripts can call target methods. Hotdoc targets appear in the build graph as `CustomTarget` instances with depfiles and explicit `extra_depends`. Subproject documentation can be merged by passing `HotdocTarget` objects, which propagates include paths, assets, extension paths, and nested dependencies. The module also respects Meson's `werror` option by adding `--fatal-warnings`.

## Risks
`generate_hotdoc_config()` temporarily changes the process cwd and must restore it on success; an exception before restore would be hazardous. Arbitrary unknown kwargs are forwarded to Hotdoc, so type validation is broad but semantic validation is delegated to Hotdoc. Dependency processing strips `-I` using `strip('-I')`, which removes any leading/trailing `-` or `I` characters rather than only the exact prefix. Installation behavior depends on `devhelp_activate` and path conventions in Hotdoc output. Pickling intentionally drops subproject references, which avoids serialization cycles but can hide expected nested data.

## Test/Build Signals
Key signals are successful `hotdoc conf` during configure, generated `.json` config and `.deps` depfile, correct custom target dependencies, `has_extensions()` behavior, and install script contents. Tests should include dependencies from internal deps, shared/static libraries, custom targets through `depends`, subproject Hotdoc targets, devhelp installation, unknown forwarded arguments, and missing or too-old `hotdoc` failures.
