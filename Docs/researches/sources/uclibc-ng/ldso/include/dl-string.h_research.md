# Research: sources/uclibc-ng/ldso/include/dl-string.h

## Purpose
Provides libc-independent string, memory, path, number-formatting, and debug-output helpers for the dynamic loader.

## Important APIs/Data Structures
In rtld builds it defines inline `_dl_strlen`, `_dl_strcat`, `_dl_strcpy`, `_dl_strcmp`, `_dl_strchr`, `_dl_strrchr`, `_dl_strstr`, `_dl_memcpy`, `_dl_memcmp`, `_dl_memset`, `and _dl_get_last_path_component`. Outside rtld it maps these names to libc functions. It also provides number conversion helpers used by early debug/error output.

## Control Flow
`IS_IN_rtld` selects self-contained inline implementations because libc may not be relocated yet. Non-rtld code uses `<string.h>`. Early formatting helpers avoid division through arch-provided `do_rem`/`do_div_10` defaults or overrides.

## Dependencies
Depends on `features.h`, `stddef.h`, `and dl-defs.h. Architecture dl-sysdep.h` may override remainder/divide helpers used for early printing.

## Integration Points
Used throughout ldso before and after relocation, especially in startup, path handling, symbol lookup diagnostics, and syscall wrappers.

## Risks
These implementations are simple and assume valid NUL-terminated input and non-overlapping copies where appropriate. Since they run before libc is available, bugs here can break loader startup with little diagnostic output.

## Test/Build Signals
Loader startup and LD_DEBUG/error paths are the main runtime signals. Unit-style compile tests should cover rtld and non-rtld modes and architectures with custom division helpers.
