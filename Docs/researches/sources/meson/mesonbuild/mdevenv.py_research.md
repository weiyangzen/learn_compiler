# Research: sources/meson/mesonbuild/mdevenv.py

## purpose

`mdevenv.py` implements `meson devenv`, which builds a developer runtime environment from configured Meson environment variables, optionally dumps it, or launches a command/shell inside it.

## important APIs/data structures

- `add_arguments(parser)` defines `-C`, `--workdir`, `--dump`, `--dump-format`, and trailing command arguments.
- `get_env(build, dump_fmt)` merges `MESON_DEVENV`, project metadata, sysroot variables, XDG defaults, and all `b.devenv` entries.
- `dump(devenv, varnames, dump_format, output)` writes environment variables in shell/export form.
- `write_gdb_script(...)` prepares GDB auto-load helper discovery for installed `*-gdb.*` files.
- `run(options)` validates build data, computes env, dumps or execs the chosen command.

## control flow

`run()` verifies `meson-private/build.dat`, loads the build, activates VS environment if requested, then calls `get_env()`. Dump mode forbids running a command and writes to stdout or the requested file. Interactive mode warns about executable wrappers, loads install data, writes optional GDB helper configuration, and chooses a shell when no command was provided. Bash and zsh receive temporary startup files with prompt and completions. On macOS with SIP enabled, `DYLD_LIBRARY_PATH` is removed with warnings. With an explicit command, the executable is resolved through the devenv `PATH`. Windows uses `subprocess.run` and exits with its code; POSIX replaces the current process with `os.execvpe`.

## dependencies

The file depends on `build.load`, `minstall.load_install_data`, `EnvironmentVariables`, path and platform helpers from `mesonlib`, `OptionKey`, and `mlog`. It shells out to PowerShell for Windows shell detection, `wine` path shortening, `gdb` support checks, and `csrutil status` on macOS.

## integration points

The command consumes build definitions of `devenv`, install data, project name, sysroot/exe wrapper properties, and VS environment settings. It affects user shells, CI scripts using `--dump`, GDB auto-load setup in the build directory, and command execution for tools that need Meson's generated environment.

## risks

POSIX execution uses `execvpe`, so code after launch does not run on success. Temporary shell startup files are kept alive only by Python object lifetime until exec/subprocess behavior. GDB `.gdbinit` modifications are user-visible and path-sensitive. macOS SIP detection treats missing output as enabled. Dump output is simple `name="value"` formatting and may not handle every shell quoting edge case.

## test/build signals

Tests should cover dump formats, command rejection with `--dump`, shell selection on Windows/POSIX, XDG defaults, sysroot-to-`QEMU_LD_PREFIX`, wine path reduction, macOS SIP filtering, GDB helper detection, and command-not-found errors. Build signals are the produced environment variables, process exit codes, and any generated `.gdbinit`/auto-load files.
