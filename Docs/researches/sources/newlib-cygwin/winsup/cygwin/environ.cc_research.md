# Research: sources/newlib-cygwin/winsup/cygwin/environ.cc

## Purpose

`environ.cc` owns Cygwin's POSIX environment array, parsing of the `CYGWIN` runtime option variable, conversion between Windows and POSIX path-valued environment variables, and construction of Windows environment blocks for child processes. It replaces/coordinates newlib environment functions so Cygwin and libc share one environment view.

## Important APIs/Data Structures

- Exported environment APIs: `getenv`, `_getenv_r`, `secure_getenv`, `putenv`, `setenv`, `unsetenv`, and `clearenv`.
- Initialization and conversion APIs: `environ_init`, `win32env_to_cygenv`, `build_env`, `getwinenveq`, `env_compare`.
- `parse_thing known[]` describes `CYGWIN` options such as `disable_pcon`, `error_start`, `export`, `glob`, `pipe_byte`, `proc_retry`, `wincmdln`, `winjitdebug`, and `winsymlinks`.
- `win_env conv_envvars[]` lists path-like variables requiring conversion: `PATH`, `HOME`, `LD_LIBRARY_PATH`, `TMPDIR`, `TMP`, and `TEMP`.
- `spenv spenvs[]` describes special Windows variables that may be retrieved, forced into child environments, or computed from `cygheap->user`.
- `lastenviron` tracks environment arrays allocated by this file.

## Control Flow

At early startup, `getenv` uses `getearly`, which reads spawn-provided `envp` or calls `GetEnvironmentVariableA`. `environ_init` later builds the real POSIX `environ`: if an `envp` is supplied, it copies it; otherwise it reads `GetEnvironmentStringsW`, converts the Windows block with `win32env_to_cygenv`, and switches `findenv_func` to `my_findenv`.

`win32env_to_cygenv` iterates the raw Windows block, converts each wide string to multibyte, maps Windows current-directory variables from leading `=` to `!`, uppercases selected important variable names, parses `CYGWIN`, converts path-like values to POSIX form, and adds a default `TERM` when missing.

`parse_options` tokenizes the `CYGWIN` value, handles `no` and `-` negation, optional `=` or `:` values, dispatches to boolean, DWORD, bit, or function handlers, and remembers normalized options. A later `parse_options(NULL)` can export remembered settings back to the environment when `export` is enabled.

`setenv` and `putenv` share `_addenv`, which updates or grows `environ`, preserves putenv ownership semantics when `overwrite < 0`, updates cached Windows conversions for special variables, and reparses `CYGWIN` changes. `unsetenv` removes all matching entries by shifting the array.

`build_env` constructs both a Cygwin-style argv array for the child and a sorted Windows wide environment block. It can merge a default Windows environment for a new token, refresh special variables from `cygheap->user`, convert POSIX path values back to Windows form, restore `!X:=` variables to `=X:=`, and add a fallback `PATH` pointing to Cygwin's installation directory when none is present.

## Dependencies

- Windows environment APIs: `GetEnvironmentStringsW`, `FreeEnvironmentStringsW`, `GetEnvironmentVariableW/A`, `SetEnvironmentVariableW`, `CreateEnvironmentBlock`, `DestroyEnvironmentBlock`.
- Path conversion APIs: `cygwin_conv_path`, `cygwin_conv_path_list`, `env_PATH_to_posix`.
- Cygwin globals and subsystems: `cygheap`, `cygheap_user`, `child_info`, `dumper_init`, `error_start_init`, `wincap`, registry/runtime option globals.
- Memory allocation from C heap and Cygwin heaps: `malloc`, `realloc`, `cmalloc_abort`, `cstrdup1`, `cfree`.

## Integration Points

- `exec.cc` and process spawn code use `build_env` to prepare child environments.
- `external.cc` uses `build_env` through `create_winenv` to synchronize or export Windows environment blocks.
- `dlfcn.cc` relies on `LD_LIBRARY_PATH` being converted into POSIX form.
- Runtime option parsing initializes behavior in signal/debugging, console, pipe, glob, symlink, and spawn retry subsystems.
- Newlib integrates through `_getenv_r` so libc calls see Cygwin's environment.

## Risks

- Environment ownership is mixed: `putenv` stores caller-owned strings while `setenv` allocates copies. Mutating a putenv string can create invalid or empty entries that `build_env` later filters only partially.
- `build_env` performs multiple conversions and merges; ordering and duplicate-elimination bugs can affect spawned process behavior.
- Special variable caches in `win_env` update the Windows process environment only for variables marked `immediate` and after initialization.
- `secure_getenv` depends on Cygwin's setuid tracking; incorrect user state could expose sensitive environment values.
- `CYGWIN` option parsing silently ignores unknown options, so typos may be hard to detect.

## Test/Build Signals

- Build signals include correct declarations for `win_env`, `spenv`, conversion functions, `cygheap_user` member functions, and runtime option globals.
- Runtime tests should cover startup conversion from Windows blocks, path list conversion round trips, `CYGWIN` parsing with quotes/negation/values, `setenv` overwrite behavior, `putenv` removal behavior, duplicate `unsetenv`, `clearenv`, setuid `secure_getenv`, new-token environment merging, fallback `TERM`, and fallback child `PATH`.
