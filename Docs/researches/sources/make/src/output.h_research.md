# Research: sources/make/src/output.h

## Purpose

`output.h` declares the small output-context interface used to route GNU Make's stdout/stderr either directly to process streams or through synchronized temporary files. It is the public contract between output implementation, job execution, and top-level make phases.

## Important APIs/Data Structures

- `struct output` contains `int out`, `int err`, and a `syncout` bit. `out`/`err` hold temp file descriptors when synchronized output is active.
- `output_context` points at the currently active output context, or `NULL` for direct stdio.
- `stdio_traced` records whether the process has emitted directory enter tracing for normal stdio.
- `FD_STDIN`, `FD_STDOUT`, and `FD_STDERR` wrap `fileno(stdin/stdout/stderr)`.
- `OUTPUT_SET(_new)` activates a context only if `_new->syncout` is true; otherwise it resets to direct stdio.
- `OUTPUT_UNSET()` clears the active context.
- `OUTPUT_TRACED()` and `OUTPUT_IS_TRACED()` manage/check trace state.
- Declared APIs include `output_write()`, `output_init()`, `output_close()`, `output_start()`, `outputs()`, and `output_dump()` unless output sync is disabled.

## Control Flow

Callers allocate or own a `struct output`, initialize it with `output_init()`, then activate it via `OUTPUT_SET()` when output should be captured. Before actual output, `output_start()` may lazily allocate temporary descriptors. `outputs()` writes messages to the current context. `output_close()` flushes/dumps and closes descriptors, while `OUTPUT_UNSET()` returns to direct stdio.

When `NO_OUTPUT_SYNC` is defined, `output_dump()` compiles away, and `OUTPUT_SET()` effectively never keeps a context whose `syncout` is false. The header is intentionally simple; the locking and temp-file details live in `output.c` and OS-specific code.

## Dependencies

`output.h` assumes `stdio.h` and `size_t` are available through `makeint.h` or prior includes. Its macros depend on globals implemented in `output.c` and on the `syncout` field of `struct output`. The declared output-sync behavior depends on `os.h` implementations and the global `output_sync` mode.

## Integration Points

- `main.c` uses `struct output make_sync` and `OUTPUT_SET()` while reading makefiles and evaluating startup output.
- `job.c` uses `struct output` in child/job structures to collect recipe output.
- `output.c` implements the declared interface.
- Diagnostics from `makeint.h` ultimately flow through `outputs()`.

## Risks

- The macros are direct global-state mutations; callers must pair `OUTPUT_SET()`/`OUTPUT_UNSET()` carefully.
- `OUTPUT_SET(_new)` evaluates `_new` more than once conceptually through field access; callers should pass stable pointers.
- The header declares `output_write()`, but this listed implementation slice does not show a definition in `output.c`; resolution may be platform- or project-wide and should be checked before relying on it.
- Because `syncout` is a bitfield, it stores only boolean state, not the specific output-sync mode.

## Test/Build Signals

- Compile/link tests should verify all declared functions, especially `output_write()`, are defined in the selected build configuration.
- Parallel recipe-output tests validate that job-owned `struct output` contexts interact correctly with `OUTPUT_SET()` and `output_close()`.
- Builds with and without `NO_OUTPUT_SYNC` validate macro fallback behavior.
