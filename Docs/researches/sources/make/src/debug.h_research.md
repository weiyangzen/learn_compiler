# Research: sources/make/src/debug.h

## Purpose

`debug.h` centralizes GNU Make's debug-level bit masks and convenience macros for conditional debug output. It lets implementation files emit debug traces without repeating `db_level` checks, indentation setup, or output flushing.

## Important APIs/Data Structures

- Debug bit masks: `DB_NONE`, `DB_BASIC`, `DB_VERBOSE`, `DB_JOBS`, `DB_IMPLICIT`, `DB_PRINT`, `DB_WHY`, `DB_MAKEFILES`, and `DB_ALL`.
- `extern int db_level` is the active debug mask.
- `ISDB(_l)` tests whether a debug level is enabled.
- `DBS(_l,_x)` prints an indented formatted message using a local `depth` variable.
- `DBF(_l,_x)` prints an indented formatted message using local `depth` and `file->name`.
- `DB(_l,_x)` prints a formatted message without indentation.

## Control Flow

Each macro expands to a `do { ... } while (0)` guard. When the requested debug bit is absent from `db_level`, the macro has no runtime output behavior. When enabled, it prints to `stdout` and immediately flushes, which is important for parallel or incremental diagnostics.

## Dependencies

The macros assume the including translation unit has declarations for `printf`, `fflush`, `stdout`, and, for `DBS`/`DBF`, `print_spaces`. `DBS` and `DBF` also assume a local `depth` variable exists, and `DBF` assumes a local `file` pointer with a `name` field. These are intentional lightweight macros rather than type-safe functions.

## Integration Points

`commands.c`, `dir.c`, `expand.c`, `file.c`, and `function.c` include this header for diagnostic output. The debug levels correspond to command-line debug modes in the wider make program: job execution, implicit rule search, database printing, makefile remaking, and "why rebuild" tracing.

## Risks

The macros evaluate only inside debug-enabled branches, but arguments passed through the `_x` tuple can still be syntactically fragile. `DBS` and `DBF` rely on local names, so moving calls into helper scopes without `depth` or `file` can break compilation. Because output is flushed eagerly, excessive verbose logging can affect performance. New debug macros must also coordinate with translation extraction configuration, as noted by the header comment.

## Test/Build Signals

Compilation with debug-output call sites is the primary build signal. Runtime signals include `make --debug` variants producing expected categories, indentation appearing in implicit-rule traces, and no output when `db_level` lacks the relevant bit. Internationalization extraction should remain valid when debug message macros change.
