# Research: sources/uclibc-ng/extra/config/util.c

## Purpose
This file provides shared utility routines for the Kconfig implementation: source file tracking, dependency file emission, growable strings, checked allocation, and simple path manipulation.

## Important APIs/Data Structures
`file_lookup` interns `struct file` records in the global `file_list`, expanding `$SYMBOL` references in file names through `sym_expand_string_value`. `file_write_dep` emits the kbuild-style dependency file used to rebuild configuration output when included Kconfig files or tracked environment variables change.

The `struct gstr helpers are str_new`, `str_assign`, `str_free`, `str_append`, `str_printf`, `and str_get. Allocation wrappers xmalloc and xcalloc terminate on out-of-memory. dir_name and base_name` mutate or return portions of path strings.

## Control Flow
Parser startup and `source handling call file_lookup to add files to file_list. When dependencies are written`, `file_write_dep creates a temporary file beside the requested output`, `lists every parsed source file under deps_config`, `adds the autoconfig target from conf_get_autoconfig_name`, `and appends ifneq guards for every symbol in sym_env_list`. The temporary file is then renamed into place.

Growable string use is straightforward: allocate or assign, append raw or formatted text, read via `str_get`, and release via `str_free`.

## Dependencies
This file includes `lkc.h and depends on globals and APIs from the Kconfig subsystem: file_list`, `sym_expand_string_value`, `sym_env_list`, `sym_get_env_prop`, `prop_get_symbol`, `conf_get_autoconfig_name`, and expression list iteration macros.

## Integration Points
`zconf.l` uses `file_lookup` during scanner initialization and nested `source` includes. Parser and UI code can use `gstr` helpers for generated strings. Build dependency generation feeds make rules so configuration headers and autoconfig files are regenerated when Kconfig inputs or environment-backed symbols change.

## Risks
`file_lookup` compares the unexpanded `name` to stored expanded names, so behavior depends on how callers pass paths. `file_write_dep` uses fixed-size `PATH_MAX+1` storage plus `strcpy`/`strcat`, so overly long dependency paths are risky. `str_printf` uses a fixed 10000-byte temporary buffer and truncates longer formatted output. `dir_name` mutates its argument in place.

## Test/Build Signals
Signals include a generated `.kconfig.d`-style dependency file containing all sourced Kconfig files, valid rebuild triggers for `option env`, and no out-of-memory or path failures during parser startup. The utility code is built as part of the generated parser translation unit through `zconf.y`.
