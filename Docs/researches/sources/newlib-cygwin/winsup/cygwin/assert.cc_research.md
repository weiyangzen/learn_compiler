# Research: sources/newlib-cygwin/winsup/cygwin/assert.cc

## Purpose

`assert.cc` overrides newlib's assertion failure handlers so Cygwin can report failures appropriately on Windows. Console processes get text output; GUI processes without `CONOUT$` get a modal Unicode message box before aborting.

## Important APIs/Data Structures

- `__assert(file, line, failedexpr)` forwards to `__assert_func` with a null function name.
- `__assert_func(file, line, func, failedexpr)` performs reporting, optional debug break, and process abort.
- Windows handles are probed with `CreateFile("CONOUT$")`.
- Reporting uses `small_printf`, `debug_printf`, `__small_swprintf`, and `MessageBoxW`.

## Control Flow

`__assert_func` attempts to open `CONOUT$`. If that fails, it builds a wide-character failure message on the stack and displays it with `MessageBoxW`. If a console exists, it closes the probe handle and prints the assertion details to both standard diagnostic output and the debug log.

When compiled with `DEBUGGING`, it calls `try_to_debug()` after reporting. It then calls `abort()` unconditionally.

## Dependencies

- `winsup.h` supplies Windows and Cygwin runtime declarations.
- `sec_none_nih` provides security attributes for the console probe.
- `MessageBoxW` is an autoloaded/user32 integration point elsewhere in the runtime.
- `try_to_debug` is only used in debug builds.

## Integration Points

- Replaces newlib's default `__assert` and `__assert_func`.
- Uses Cygwin's small formatting functions instead of full stdio-heavy formatting.
- Gives GUI applications a visible failure path even when no console is attached.

## Risks

- The stack allocation sizes the message from `failedexpr` but also includes file/function text; unusually long names could stress the buffer assumption.
- The GUI path requires user32/message-box availability during assertion failure.
- The function always aborts, so any reporting failure is terminal.

## Test/Build Signals

- Assert-failure tests should verify console and non-console behavior separately.
- Debug builds should exercise the `try_to_debug` path.
- Link/build correctness is visible by confirming these symbols override newlib's implementations.
