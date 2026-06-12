# Research: sources/valgrind/coregrind/launcher-darwin.c

## Purpose

`launcher-darwin.c` implements the installed Darwin `valgrind` front-end. It is a normal hosted program that parses early launcher options, determines the requested tool, selects an installed Valgrind architecture compatible with the client executable, prepares Valgrind-specific environment entries, hides `DYLD_` variables from captive dyld startup, and `execve()`s the real stage-2 tool executable under `VALGRIND_LIB`.

## Important APIs/Data Structures

- `valid_archs[]` maps Darwin `cpu_type_t` values to Apple architecture names and Valgrind architecture names: `i386`/`x86`, `x86_64`/`amd64`, `arm`, `ppc`, and `ppc64`.
- `name_for_cputype()` converts a Mach-O CPU type into a Valgrind architecture name.
- `barf()` is the fatal diagnostic path and exits with a `valgrind:` prefix.
- `find_client()` searches `PATH` for a client executable when the client name is not already a path.
- `fat_has_cputype()` tests whether a fat Mach-O header contains a CPU type.
- `select_arch()` reads the first 4096 bytes of the client executable and chooses an architecture from thin or fat Mach-O headers.
- Compile-time macros from the build include `VG_LIBDIR` and `VG_PLATFORM`; runtime environment keys include `VALGRIND_LIB`, `VALGRIND_LAUNCHER`, and `VALGRIND_STARTUP_PWD_<ppid>_XYZZY`.

## Control Flow

`main()` first scans arguments before full startup to count `-d`, find `--tool=`, find `--arch=`, and identify the client executable position. It starts the Valgrind debug log, defaults the tool to `memcheck`, and rewrites `.app` directory clients to `Contents/MacOS/<AppName>` when possible.

It chooses `valgrind_lib` from the `VALGRIND_LIB` environment variable or the compiled `VG_LIBDIR`. It then filters `valid_archs[]` in place by checking for executable `vgpreload_core-<arch>-darwin.so` files under `valgrind_lib`, using those files as the installed-architecture marker.

Next it derives the default architecture from the configured `VG_PLATFORM`. If `--arch=` was supplied, it accepts either Apple or Valgrind architecture spelling. Without `--arch=`, it selects from the client executable: thin Mach-O returns its CPU type; fat Mach-O prefers the configured default architecture if present, otherwise any installed supported architecture. If no client or no detectable architecture exists, it falls back to the default.

The launcher records the current directory, reconstructs its own executable path from Darwin's extra `apple` argument after `envp`, and builds a new environment containing `VALGRIND_LAUNCHER` and startup working-directory state while preserving the extra Apple argument. It mutates existing `DYLD_` variables to `VYLD_`, removes `--arch=` from the forwarded argv, builds `<valgrind_lib>/<tool>-<arch>-darwin`, validates it is executable, and calls `execve()`.

## Dependencies

- Uses Darwin Mach-O headers `mach-o/fat.h` and `mach-o/loader.h` to inspect thin and fat binaries.
- Uses Valgrind public core headers for debug logging, environment key names, and launcher constants: `pub_core_debuglog.h`, `pub_core_vki.h`, `pub_core_libcproc.h`, and `pub_core_ume.h`.
- Depends on compile-time `VG_LIBDIR` and `VG_PLATFORM` definitions provided by `coregrind/Makefile.am`.
- Depends on installed `vgpreload_core-<arch>-darwin.so` files as architecture availability indicators.
- Uses standard hosted C/POSIX APIs: `open`, `read`, `close`, `access`, `stat`, `getcwd`, `basename`, `asprintf`, `malloc`, `strdup`, and `execve`.

## Integration Points

- Selected as `valgrind_SOURCES` for Darwin by `sources/valgrind/coregrind/Makefile.am`.
- The architecture naming convention must match built tool executables such as `memcheck-amd64-darwin` and preload markers such as `vgpreload_core-amd64-darwin.so`.
- `VALGRIND_LAUNCHER` is passed to stage 2 so recursive child-process launches can find the original launcher.
- `VALGRIND_STARTUP_PWD_<ppid>_XYZZY` passes the user's original working directory to later Valgrind startup code.
- The `DYLD_` to `VYLD_` rewrite is coupled with Darwin init-image code that changes those variables back at the right time.
- App bundle handling integrates command-line Darwin UX with Valgrind's executable-based architecture detection.

## Risks

- `find_client()` uses a fixed `PATH_MAX` buffer with `strcpy`/`strcat`; very long `PATH` entries or client names could overflow.
- `select_arch()` requires reading exactly 4096 bytes. Smaller scripts or short binaries return `NULL`, forcing default architecture selection.
- `valid_archs[]` is zeroed in place for uninstalled architectures; later loops must tolerate zeroed entries, and most do by checking names/types through comparisons.
- The Darwin extra `apple` argument after `envp` is non-standard process ABI knowledge. Changes in how macOS passes this value could break launcher path reconstruction.
- Environment mutation changes `envp[i][0]` for `DYLD_` entries in place. That assumes the environment strings are writable.
- Fat-binary selection prefers configured default architecture when present, not necessarily the user's current process architecture or all viable alternatives.
- App bundle rewriting allocates `newclient` via `asprintf` and intentionally keeps it for argv forwarding; this is harmless before `execve()` but not general reusable library behavior.

## Test/Build Signals

- A Darwin build should compile this file into the `valgrind` binary with `m_debuglog.c`.
- Running `valgrind -d --tool=<tool>` should emit launcher debug messages about tool selection, `valgrind_lib`, installed architectures, selected architecture, launcher path, and final tool path.
- With `VALGRIND_LIB` set to a test directory, architecture availability should follow presence or absence of `vgpreload_core-<arch>-darwin.so`.
- `--arch=x86_64` and `--arch=amd64` should both select `amd64`; unknown architecture strings should fail via `barf()`.
- Thin and fat Mach-O clients should drive `select_arch()` toward matching Valgrind architecture names; scripts or unreadable clients should fall back or fail as described.
- Successful execution replaces the launcher process with `<valgrind_lib>/<tool>-<arch>-darwin`; missing tool executables should produce a clear `tool '<name>' not installed` error.
