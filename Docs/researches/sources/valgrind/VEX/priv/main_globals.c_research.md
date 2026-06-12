# Research: sources/valgrind/VEX/priv/main_globals.c

## Purpose

`main_globals.c` defines the library-wide global state for the VEX library. The file is deliberately small: it centralizes initialization status, failure and logging callbacks, debug/trace settings, and the global `VexControl` configuration used by optimization and translation code.

The comments state that these are the only library-wide globals, making the file the storage-definition counterpart to the global declarations consumed throughout VEX.

## Important APIs/Data Structures

- `Bool vex_initdone = False` records whether VEX library initialization has completed.
- `void (*vex_failure_exit)(void) = NULL` is a noreturn failure-exit callback used when VEX must abort through an embedding-provided hook.
- `void (*vex_log_bytes)(const HChar*, SizeT nbytes) = NULL` is the logging output callback.
- `Int vex_debuglevel = 0` stores the debug paranoia level.
- `Int vex_traceflags = 0` stores trace/diagnostic feature flags.
- `VexControl vex_control = { 0,0,VexRegUpd_INVALID,0,0,False,0,False }` stores the process-wide optimizer/translator control settings, including register-update policy and optimization-related switches used by files such as `ir_opt.c`.

No functions are implemented here; the file only provides global storage.

## Control Flow

The file participates in control flow indirectly. During startup, initialization code is expected to set `vex_initdone`, install `vex_failure_exit` and `vex_log_bytes`, and populate `vex_control` with valid settings. Later translation and optimization code reads these globals to decide whether to emit diagnostics, how aggressively to optimize, how to handle register updates, and how to report failures.

Because the globals are initialized to conservative zero or invalid values, use before proper initialization should be visible either as disabled behavior, missing callbacks, or assertion/policy failures in consumers that require valid control settings.

## Dependencies

`main_globals.c` includes `libvex_basictypes.h` for scalar VEX types and includes `main_util.h` plus `main_globals.h` for utility/global declarations. The `VexControl` type and `VexRegUpd_INVALID` value are provided through the included headers.

The file has no dependency on optimizer internals, but optimizer code depends on this file's storage for `vex_control`, debug settings, and logging/failure hooks declared elsewhere.

## Integration Points

- Library initialization integrates by writing `vex_initdone`, callbacks, debug settings, trace flags, and `vex_control`.
- Error handling integrates through `vex_failure_exit`, whose noreturn attribute tells the compiler and callers that the callback does not return.
- Logging and diagnostics integrate through `vex_log_bytes`, `vex_debuglevel`, and `vex_traceflags`.
- Optimization integrates through `vex_control`; `ir_opt.c` reads fields such as optimization level, expression folding enablement, verbosity, unroll threshold, and register-update behavior.

## Risks

- These globals are process-wide mutable state. Multiple clients or concurrent translation contexts must coordinate updates or risk cross-translation configuration leakage.
- The default `vex_control` contains `VexRegUpd_INVALID`, so consumers that require a real register-update policy must only run after initialization.
- Callback pointers default to `NULL`. Any path that calls them before initialization would fail unless guarded by its caller.
- Since this file owns the definitions, duplicate definitions elsewhere would create link errors, while mismatched declarations in `main_globals.h` would create ABI or compile problems.

## Test/Build Signals

Build signals include successful linkage of every external global declared in `main_globals.h` and absence of duplicate symbol definitions. Compiler diagnostics should also preserve the noreturn contract on `vex_failure_exit`.

Runtime tests should verify that initialization installs non-NULL callbacks where required, flips `vex_initdone`, and writes a valid `vex_control` before optimizer or translator entry points run. Optimizer tests that change `vex_control` should restore it afterward to avoid contaminating later tests.
