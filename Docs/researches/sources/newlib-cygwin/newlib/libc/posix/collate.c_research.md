# Research: sources/newlib-cygwin/newlib/libc/posix/collate.c

## Purpose
`collate.c` implements Newlib's locale collation table loading and lookup helpers used by string collation, regex ranges, fnmatch, and glob.

## Important APIs/data structures
The file defines global collation state: `__collate_load_error`, `__collate_substitute_nontrivial`, `__collate_version`, `__collate_substitute_table`, `__collate_char_pri_table`, and `__collate_chain_pri_table`. Public internal functions include `__collate_load_tables`, `__collate_substitute`, `__collate_lookup`, `__collate_strdup`, and `__collate_err`.

## Control flow
`__collate_load_tables` rejects missing, `C`, or `POSIX` encodings, constructs a locale path under `_PathLocale`, opens `LC_COLLATE`, validates the version, reads substitution, character priority, and chain priority tables, and then detects whether substitutions are nontrivial. `__collate_substitute` expands an input string through the substitution table, reallocating as needed. `__collate_lookup` checks chain priorities before falling back to a single-character priority. `__collate_err` writes an error message to stderr and exits.

## Dependencies
The source includes `namespace.h`, `rune.h`, stdio/stdlib/string/errno/unistd headers, `sysexits.h`, `un-namespace.h`, and `collate.h`. It depends on `_PathLocale`, `_strerror_r`, `_REENT`, `reallocf`, locale files matching `COLLATE_VERSION`, and standard file I/O.

## Integration points
`collate.h` declares the data and helpers. `collcmp.c` uses collation range comparison, while `fnmatch.c`, `glob.c`, and regex code depend on collation state to interpret ranges and locale-sensitive behavior.

## Risks
The path construction uses `strcpy`/`strcat` with a comment relying on fixed-size encoding constraints; invalid assumptions can overflow `buf`. Locale file format and structure layout must match exactly. Global mutable state is not protected by locks here, so concurrent locale loading may race. `__collate_err` exits the process on allocation failure.

## Test/build signals
Tests should load `C`/`POSIX` and nontrivial locale data, validate substitutions, chain lookup precedence, and error paths for missing or wrong-version files. Build signals include resolved `_PathLocale`, `_strerror_r`, `reallocf`, and consistent struct sizes with `collate.h`.
