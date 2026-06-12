# Research: sources/meson/mesonbuild/minit.py

## purpose

`minit.py` implements `meson init`, creating a new Meson project from existing source files or generating a sample project in an empty directory. It can optionally configure and build the generated project.

## important APIs/data structures

- Constants define supported source suffixes, supported languages, default project type, and default version.
- `DEFAULT_TYPES` enumerates executable and library sample types.
- `add_arguments(parser)` defines project metadata, source files, language, build options, overwrite behavior, and project type.
- `autodetect_options(options, sample=False)` fills missing name, executable, source file, and language fields.
- `create_sample(options)` delegates sample generation to Meson's template factory.
- `run(options)` is the CLI entry point.

## control flow

`run()` validates and changes into the working directory. If the directory is empty, it autodetects sample metadata, defaults language to C when unspecified, and creates a sample executable or library. If the directory is non-empty, it detects source files by suffix, infers language from the first recognized suffix priority, rejects an existing `meson.build` unless `--force`, and writes a build definition with `create_meson_build()`. When `--build` is set, it optionally removes an existing builddir under `--force`, runs `meson setup`, loads the build, activates VS environment if configured, and runs ninja.

## dependencies

The module depends on Meson `build`, `mesonlib`, `mlog`, forbidden internal target names, `detect_ninja`, template helpers, `OptionKey`, `Path`, `glob`, `subprocess`, `shutil`, and regular expressions.

## integration points

It is registered as the `init` command by `mesonmain`. It writes `meson.build` files or sample source files using Meson's template subsystem. Optional build mode immediately integrates with setup, coredata loading, VS environment activation, and ninja execution.

## risks

Autodetection uses current directory state after `chdir`, so caller cwd matters. Language detection follows a fixed suffix priority and may not match mixed-language user intent. Project names for samples must be valid identifiers, but non-sample paths rely more on template behavior. `--force` can remove an existing build directory during optional build.

## test/build signals

Tests should cover empty versus non-empty directories, name/executable defaults, invalid sample directory names, forbidden executable names, language detection for each suffix, existing `meson.build` with and without `--force`, sample executable/library generation, and optional build success/failure. Build signals include generated files, setup return code, ninja return code, and VS environment log messages.
