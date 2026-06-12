# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/jit-helpers.py

## Purpose

`jit-helpers.py` is a GDB helper that labels JIT frames using perf map files emitted by Cranelift JIT.

## Important APIs/Data Structures

Important APIs/data are `jitmap_raw`, `jit_functions`, `JitDecorator`, `JitFilter`, and registration in `gdb.current_progspace().frame_filters`.

## Control Flow

The filter reads `/tmp/perf-<pid>.map`, parses address/size/name entries, then decorates frames whose program counters fall within a JIT function range so GDB backtraces display the JIT function name.

## Dependencies

Dependencies are GDB's Python API, `gdb.FrameDecorator`, selected inferior PID, and Cranelift JIT perf map output.

## Integration Points

It integrates with debugging cg_clif JIT mode, especially when normal unwind/debug metadata is incomplete.

## Risks

Risks include missing perf map files, map parsing failures for names containing spaces, repeated file reads per frame, and reliance on GDB unwinder heuristics because no real unwinder is registered.

## Test/Build Signals

Signals are loading the script in GDB and seeing JIT frame names replaced with entries from `/tmp/perf-<pid>.map` in backtraces.
