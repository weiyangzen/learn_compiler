# Research: sources/meson/mesonbuild/mcompile.py

## purpose

`mcompile.py` implements `meson compile`, a backend-agnostic build command that validates a Meson build directory, maps Meson target names to backend targets, constructs the backend command, activates the Visual Studio environment when needed, and executes the build tool.

## important APIs/data structures

- `add_arguments(parser)` defines targets, `--clean`, `-C`, jobs/load/verbose switches, and backend pass-through arguments.
- `run(options)` is the command entry point.
- `ParsedTargetName` parses `[path/]name[.suffix][:type]` target selectors.
- `parse_introspect_data(builddir)` reads `meson-info/intro-targets.json` and groups targets by name.
- `get_target_from_intro_data(...)` resolves target selectors, detects ambiguity, and formats disambiguation suggestions.
- Backend constructors are `get_parsed_args_ninja`, `get_parsed_args_vs`, and `get_parsed_args_xcode`.

## control flow

`run()` validates that `meson-private/coredata.dat` exists, rejects simultaneous target selection and clean, loads the build object, activates MSVC environment variables if configured, and dispatches by the `backend` option. Ninja commands use detected ninja, optional `-C`, `-j`, `-l`, `-v`, extra ninja args, resolved output filenames or alias/run names, and optional `clean`. Visual Studio commands locate the single `.sln`, map normal targets to `-target:` names, handle run/alias targets by invoking their `.vcxproj` directly, map jobs to `-maxCpuCount`, strip `PLATFORM` from the environment, and append extra VS args. Xcode changes into the builddir, uses `xcodebuild -parallelizeTargets`, appends targets, clean semantics, and job args. Finally `Popen_safe` runs the command with stdout/stderr connected to the terminal.

## dependencies

The module depends on `build.load`, `coredata` option access through `OptionKey`, `detect_ninja`, `setup_vsenv`, `join_args`, `listify_array_value`, and `mesonlib.Popen_safe`. It reads Meson's introspection JSON schema and uses `Path` heavily for builddir-relative target normalization.

## integration points

This command is registered by `mesonmain.CommandLineParser` as `compile`. It consumes data written by setup/introspection (`coredata.dat`, `intro-targets.json`, generated `.sln`/Xcode projects/build.ninja) and provides a stable CLI over different backends. Target name parsing is part of the public `meson compile TARGET` UX, so its accepted formats must stay aligned with documentation and shell completions.

## risks

Ambiguous target resolution depends on introspection IDs and filenames; schema changes can break selector matching. VS run target handling is special because disabled projects cannot be invoked through the solution target mechanism. Xcode changes process cwd, which can affect subsequent code if an exception path reuses the process. Clean plus targets is deliberately disallowed in Meson's wrapper even though some backends may support target-specific clean.

## test/build signals

Tests should exercise target parsing, invalid target types, ambiguous names, path/type/suffix disambiguation, missing `intro-targets.json`, each backend command construction, run/alias targets, `--clean`, pass-through arg parsing, and MSVC environment activation. Build signals are the logged backend command and the backend process return code.
