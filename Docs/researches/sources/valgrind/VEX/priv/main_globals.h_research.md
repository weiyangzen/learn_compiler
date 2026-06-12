# Research: sources/valgrind/VEX/priv/main_globals.h

## Purpose
`main_globals.h` declares VEX's library-wide mutable state. It centralizes initialization status, failure/log callbacks, debug knobs, trace flags, and the active `VexControl` so the rest of private VEX code can coordinate through a small set of globals rather than passing those controls through every helper.

## Important APIs/Data Structures
- `vex_initdone` records whether `LibVEX_Init` has completed.
- `vex_failure_exit` is the noreturn callback used by assertions, panics, and fatal errors.
- `vex_log_bytes` is the low-level logging callback consumed by `vex_printf`.
- `vex_debuglevel`, `vex_traceflags`, and `vex_control` carry runtime debugging, tracing, and optimizer/front-end controls.
- `VEX_TRACE_FE`, `VEX_TRACE_OPT1`, `VEX_TRACE_INST`, `VEX_TRACE_OPT2`, `VEX_TRACE_TREES`, `VEX_TRACE_VCODE`, `VEX_TRACE_RCODE`, and `VEX_TRACE_ASM` define bit positions for each trace stage.

## Control Flow
This header has no executable control flow. The globals are initialized/updated by `main_main.c` and `main_globals.c`, then read by utility, front-end, optimizer, and back-end code. Trace flags gate diagnostic printing at translation phases.

## Dependencies
The file depends on `libvex_basictypes.h` for scalar typedefs such as `Bool`, `Int`, `SizeT`, and `HChar`, and on `libvex.h` for `VexControl`. Consumers depend on it for cross-module access to VEX state.

## Integration Points
`main_util.c` uses the callbacks and trace/debug globals for allocation failures, assertions, and logging. `main_main.c` assigns `vex_control`, `vex_debuglevel`, `vex_traceflags`, and `vex_initdone`. Architecture translators use the trace flag constants through `DIP`-style macros.

## Risks
Because these are library-wide globals, concurrent translations sharing one VEX instance can race on `vex_traceflags`, allocation state, callbacks, and `vex_control`. Adding new trace bits must avoid collisions with the existing low eight bits. Failure or log callbacks must be set before any assertion path can run safely.

## Test/Build Signals
Build failures here usually show as unresolved externs if `main_globals.c` is not linked or as type mismatches if `libvex.h` changes `VexControl`. Runtime signals include trace output appearing at the intended stages and assertion/panic paths calling the configured `vex_failure_exit`.
