# Research: sources/valgrind/coregrind/pub_core_basics.h

## Purpose
Acts as the baseline include for core C files, importing common Valgrind types and defining the architecture-dependent starting register bundle used for stack unwinding.

## Important APIs/Data Structures
The central structure is `UnwindStartRegs`, with common `r_pc` and `r_sp` fields plus architecture-specific union fields for frame pointers, link registers, and other unwind inputs.

## Control Flow
No runtime flow is implemented. Stack walking code receives populated `UnwindStartRegs` from machine/thread state helpers and passes it into unwinding routines.

## Dependencies
Includes `pub_tool_basics.h`.

## Integration Points
Used by stacktrace, machine, assertions, scheduler, syscall, signal, and many other core headers for shared types and `VG_` naming.

## Risks
The struct is intentionally placed here to avoid module cycles. Adding fields or changing widths can break cross-architecture unwinding and ABI assumptions.

## Test/Build Signals
All core C compilation depends on this header. Stacktrace tests across supported architectures are the practical validation for register layout correctness.
