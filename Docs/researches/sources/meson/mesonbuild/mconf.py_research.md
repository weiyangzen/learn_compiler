# Research: sources/meson/mesonbuild/mconf.py

## purpose

`mconf.py` implements `meson configure`, used to print or modify build options. It can operate on a configured build directory or on a source directory to show default option values through AST introspection.

## important APIs/data structures

- `add_arguments(parser)` registers built-in option arguments, builddir, `--clearcache`, pager control, and `-U` option removal.
- `Conf(build_dir)` loads build/source configuration and owns printing and saving.
- `Conf.print_conf(pager)` organizes all option groups and emits aligned output.
- `run_impl(options, builddir)` applies option changes and cache clearing.
- Helpers `stringify`, `has_option_flags`, and `is_print_only` normalize output and mode decisions.
- `ConfException` distinguishes configuration-location failures.

## control flow

`run()` parses command-line option syntax, resolves the build directory, and calls `run_impl()`. `Conf.__init__()` first detects a build directory by `meson-private`, loads `build.dat`, reloads updated project option files when hashes differ, and sets `default_values_only=False`. If the path is a source directory with `meson.build`, it runs `IntrospectionInterpreter` under suppressed logging and sets `default_values_only=True`. Printing groups options into core, backend, base, compiler, directory, testing, module, project, and subproject sections, then formats four columns. Mutation mode calls `coredata.set_from_configure_command`, updates the command-line file, clears dependency cache if requested, saves coredata, and updates introspection files.

## dependencies

The module depends on `build`, `cmdline`, `coredata`, `options`, `environment`, `mintro`, `mlog`, AST introspection classes, `OptionInterpreter`, and `MachineChoice`/`OptionKey`. It also uses `hashlib` for option-file change detection, `shutil.get_terminal_size`, and `textwrap`.

## integration points

`mesonmain` registers this as `configure`. It reads and writes core configuration state, updates `meson-info` build option metadata, and coordinates with `cmdline` persistence so later reconfigure/setup commands see the same options. It also provides source-tree default option reporting for users who have not configured a build directory.

## risks

The build-directory/source-directory dual mode means write operations must reject source-only introspection; `run_impl` enforces this. Option-file reload only covers known configured subprojects and cannot discover new unconfigured subproject options. Aligned output mutates `AnsiDecorator.text` when adding margins, so reuse of decorator objects would be risky. Broken pipes from pagers are intentionally swallowed.

## test/build signals

Tests should verify printing for build and source dirs, option grouping, pager behavior, `-D`/`-U` parsing through `cmdline`, cache clearing, option-file hash refresh, subproject option display, and introspection updates after saving. Build signals include changed `coredata.dat`, updated `meson-info`, and warnings when a source directory is used.
