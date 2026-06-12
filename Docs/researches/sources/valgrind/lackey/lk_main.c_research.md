# Research: sources/valgrind/lackey/lk_main.c

## Purpose
This file implements Lackey, an example Valgrind tool for simple measurement and tracing. It can count basic execution events, count IR loads/stores/ALU operations by type, trace instruction and data memory accesses, and trace superblock entry addresses.

## Important APIs/Data Structures
Command-line state is held in `clo_basic_counts`, `clo_detailed_counts`, `clo_trace_mem`, `clo_trace_sbs`, and `clo_fnname`. Basic counters use `ULong` globals for function calls, superblocks, IR statements, guest instructions, and conditional jumps. Detailed counts use `Op`, `N_OPS`, `N_TYPES`, `type2index`, `nameOfTypeIndex`, and `detailCounts`. Memory tracing uses `EventKind`, `Event`, `events`, and `events_used`. Valgrind tool APIs include `VG_(basic_tool_funcs)`, `VG_(needs_command_line_options)`, `unsafeIRDirty_0_N`, `VG_(fnptr_to_fnentry)`, and `VG_DETERMINE_INTERFACE_VERSION`.

## Control Flow
Initialization starts at `lk_pre_clo_init`, which registers metadata, callbacks, and option handlers. `lk_process_cmd_line_option` parses options. `lk_post_clo_init` initializes detailed counters. `lk_instrument` deep-copies each IRSB, scans statements, inserts dirty helper calls before or around relevant IR statements, flushes pending memory events before exits and at block end, and returns the instrumented block. `lk_fini` prints summaries at process exit.

## Dependencies
The file depends on Valgrind public tool headers for assertions, printing, debuginfo, options, machine helpers, and VEX IR definitions. It assumes host and guest word types match. Function-entry counting depends on debuginfo via `VG_(get_fnname_if_entry)`.

## Integration Points
Lackey integrates with Valgrind as a normal tool through `VG_(basic_tool_funcs)`. Its instrumentation path is an example for other tools that need VEX IR scanning, memory access tracing, helper insertion, or command-line option registration.

## Risks
Instrumentation ordering is delicate. Pending memory events must be flushed before exits, and instruction-read events must remain in the event list to preserve load/store merge behavior. The CAS block contains a duplicated `IRType dataTy;` declaration in the viewed source, which would be a compile failure if not hidden by local compiler behavior or later source correction. Counts can be skewed by VEX SB chasing, kernel work not being traced, or Valgrind-internal replacement code.

## Test/Build Signals
Building Lackey is the first signal. Runtime checks should run Lackey with `--basic-counts`, `--detailed-counts`, `--trace-mem`, and `--trace-superblocks` on small programs. The `lackey/tests` harness filters stderr for stable expected output.
