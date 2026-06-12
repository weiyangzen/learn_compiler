# Research: sources/valgrind/coregrind/launcher-linux.c

## Purpose

This file implements the Linux/Solaris Valgrind stage-1 launcher. It is a normal host process whose responsibility is to choose the correct platform-specific stage-2 Valgrind executable by examining the client program, set up launcher metadata in the environment, and `execve` the chosen tool binary.

## Important APIs/Data Structures

- `barf(format, ...)` emits fatal launcher diagnostics and terminates.
- `find_client(clientname)` searches `PATH` for executable and readable clients, returning a heap-allocated resolved path or a duplicate of the original name.
- `select_platform(clientname)` reads client headers, handles shebang recursion, and maps ELF identity fields to Valgrind platform strings.
- `main(argc, argv, envp)` performs option pre-scan, default tool/platform selection, launcher path discovery, environment augmentation, and stage-2 `execve`.
- `valgrind_lib` defaults to `VG_LIBDIR` and can be overridden by `VALGRIND_LIB`.

The key inspected structure is a 4096-byte union containing `Elf32_Ehdr` and `Elf64_Ehdr`. Platform mapping uses `EI_CLASS`, `EI_DATA`, `EI_OSABI`, `e_machine`, and selected machine flags such as MIPS ABI flags.

## Control Flow

`main` first scans arguments before full Valgrind startup: `-d` controls debug-log level, `--tool=` selects the tool, and the first client argument is recorded. It starts debug logging and defaults the tool to `memcheck` if omitted.

The default platform is derived from compile-time `VG_PLATFORM`, with Linux accepting many targets (`x86-linux`, `amd64-linux`, `ppc32-linux`, `ppc64be-linux`, `ppc64le-linux`, `arm-linux`, `arm64-linux`, `s390x-linux`, `mips32-linux`, `mips64-linux`, `nanomips-linux`, and `riscv64-linux`) and Solaris accepting `x86-solaris`/`amd64-solaris` via `SOLARIS_LAUNCHER_DEFAULT_PLATFORM`. If a client exists, `select_platform` tries to classify it; failure falls back to the default.

`select_platform` resolves bare command names through `PATH`, reads a header, and handles scripts by extracting the shebang interpreter. Empty shebang interpreters fall back to `/bin/sh`, or Android's `/system/bin/sh`. ELF classification then maps endianness, word size, OS ABI, machine type, and ABI flags to a platform string.

The launcher path is read from `/proc/self/exe` on Linux or `/proc/self/path/a.out` on Solaris. Failure is non-fatal but disables reliable `--trace-children=yes`. The environment is copied with a new `VALGRIND_LAUNCHER=<launcher_name>` entry. The stage-2 executable path is formatted as `<valgrind_lib>/<toolname>-<platform>` and executed.

## Dependencies

The file uses standard Unix and C library functions (`open`, `read`, `close`, `access`, `readlink`, `execve`, `malloc`, `realloc`, `strdup`, `getenv`, `strerror`) and ELF constants. It includes Valgrind public headers for debug logging, virtual kernel interface compatibility, `VALGRIND_LIB`, `VALGRIND_LAUNCHER`, `VKI_BINPRM_BUF_SIZE`, and generated platform macros.

## Integration Points

This executable is the first user-facing process for Linux and Solaris Valgrind runs. It selects stage-2 binaries whose names combine tool and platform, for example `memcheck-amd64-linux`. The environment variable it injects is consumed by later Valgrind exec wrappers so child processes can be reinvoked through the same launcher.

The platform strings produced here must match the built stage-2 filenames and the platform names known to Valgrind's build system.

## Risks

- Platform detection defaults when client reading or classification fails, so a wrong default can lead to a confusing stage-2 startup failure.
- ELF classification is a hard-coded matrix; adding architecture/ABI support requires updating the classifier and the accepted `VG_PLATFORM` list.
- `find_client` only treats `access(R_OK|X_OK)` as usable; execute-only files are rejected with a read-permission error because the launcher must read headers.
- Script recursion classifies the interpreter, not the script content. Multi-argument shebangs are truncated at the interpreter path.
- `readlink` failure is tolerated but makes trace-children behavior incomplete.

## Test/Build Signals

Build signals include successful compilation across Linux and Solaris platform macro combinations, especially where older system headers lack newer ELF constants that this file defines locally. Runtime checks should cover native ELF clients, shell scripts, clients found via `PATH`, clients behind `--`, and explicit `--tool=` values. Negative tests should exercise unreadable clients, unknown ELF platforms, missing stage-2 toolfiles, and failed `/proc` launcher path lookup.
