# Research: sources/uclibc-ng/libc/unistd/usershell.c

## Purpose

`usershell.c implements the BSD-style setusershell()`, `getusershell()`, `and endusershell() APIs for iterating valid login shells. The implementation reads _PATH_SHELLS when available and falls back to built-in /bin/sh and /bin/csh` defaults when the shell list cannot be opened.

## Important APIs and Data Structures

- `void setusershell(void)` resets state and loads the shell list.
- `char *getusershell(void)` returns the next shell string, lazily calling `setusershell()` if needed.
- `void endusershell(void)` closes parser state and frees allocated shell strings.
- `static const char * const defaultsh[]` holds fallback shell names from `_PATH_BSHELL` and `_PATH_CSHELL`.
- `static char *shellb, **shells` store the allocated vector and current iterator position, with `shellb` used as a byte pointer to the vector allocation.
- `static parser_t *shellp` tracks the open parser from `internal/parse_config.h`.

## Control Flow

The file is compiled only for BSD or pre-Unix98 X/Open feature environments. `getusershell()` checks whether `shells` is initialized; if not, it calls `setusershell()`. It returns the current string and advances the vector pointer until a NULL terminator is reached.

`setusershell() first calls endusershell() to discard any prior state. It opens _PATH_SHELLS; on failure it points shells at the static defaults. On success it repeatedly calls config_read() with comment and whitespace delimiters`, `grows the vector with realloc()`, `duplicates each shell token with strdup()`, `and stores a NULL terminator after the most recent entry. At the end`, `shells` is reset to the start of the allocated vector.

`endusershell()` frees each duplicated string only when an actual parser is open, closes the parser, frees the vector allocation, and clears global state. The fallback-default case has no allocated strings and no parser to close.

## Dependencies

The implementation depends on `<paths.h> for _PATH_SHELLS`, `_PATH_BSHELL`, `and _PATH_CSHELL; <stdlib.h> and <string.h> for allocation and duplication; <unistd.h> for declarations and feature gating; and internal/parse_config.h for config_open()`, `config_read()`, `and config_close(). It depends at runtime on the presence and readability of /etc/shells or the platform's configured _PATH_SHELLS`.

## Integration Points

These APIs are used by account, login, FTP, and shell-validation code that wants the system's accepted login shells. The functions are exported with hidden libc definitions for internal calls. The behavior is intentionally compatible with historical manpage semantics: unreadable shell lists behave as if the default shells were present.

## Risks

State is stored in file-scope globals, so the iterator is not thread-safe and concurrent callers can race or corrupt iteration. `realloc()` and `strdup()` failures are not checked; allocation failure can leak prior state or leave NULL entries in ways callers cannot distinguish from end-of-list. The code casts `shellb` between `char *` and `char **`, which works as an allocation handle but obscures type intent. `endusershell()` frees duplicated strings only when `shellp` is non-NULL, so state invariants rely on allocated shell vectors only being produced with an open parser.

## Test and Build Signals

Build coverage should include configurations where the feature guard includes and excludes these APIs. Runtime tests should cover a readable shells file with comments and whitespace, fallback behavior when `_PATH_SHELLS` cannot be opened, repeated `setusershell()` resets, exhaustion returning NULL, and `endusershell()` cleanup followed by a fresh iteration. Memory-checking tests are useful around allocation failures or malformed shell files because the implementation does not explicitly handle allocation errors.
