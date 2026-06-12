# Research: sources/newlib-cygwin/libgloss/mep/mep-bb.c

## Purpose
Runtime support for GCC basic-block profiling/tracing on MeP.

## Important APIs/Data Structures
Defines `struct bb`-oriented hooks including `__bb_exit_func`, `__bb_init_func`, `__bb_fork_func`, `__bb_init_prg`, `__bb_trace_func`, `__bb_trace_func_ret`, `__bb_init_file`, `__bb_trace_ret`, and `__bb_init_trace_func`. Maintains global lists and trace state such as `bb_head`, `bb_tracefile`, `bb_hashbuckets`, `bb_func_head`, `bb_callcount`, `bb_mode`, and `bb_stack`.

## Control Flow
Initialization links instrumented block tables into global state. Trace functions update edge/call tracking as instrumented code runs. Exit handlers write profiling data and close optional compressed trace files.

## Dependencies
Depends on stdio, time, allocation, environment/filesystem behavior, and GCC's historical basic-block instrumentation ABI.

## Integration Points
Linked into MeP programs built with basic-block profiling options so compiler-emitted hooks have runtime definitions.

## Risks
Large global mutable state is not thread-safe. File and gzip pipe support may not exist on bare-metal targets. Instrumentation ABI drift can break hook signatures.

## Test/Build Signals
Instrumented programs should link and emit expected `.bb`/trace data at exit. Builds without filesystem support may need this runtime excluded or stubbed.
