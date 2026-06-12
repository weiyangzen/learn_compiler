# Research: sources/newlib-cygwin/libgloss/moxie/sim-time.c

## Purpose
This Moxie simulator file implements `time`, `_times`, and `_gettimeofday` around an inline-assembly `_sim_time` SWI helper.

## Important APIs/Data Structures
Important symbols: `time`, `_times`, `_gettimeofday`. Data structures/macros: `struct tms`, `struct timeval`.

## Control Flow
`_sim_time` issues `SYS_time`; `time` returns that value and optionally stores it; `_times` and `_gettimeofday` derive coarse timing values from the same source.

## Dependencies
It depends on `../syscall.h`, `time.h`, `sys/times.h`, `sys/time.h`, and the simulator SWI convention.

## Integration Points
The Moxie make fragment places this object in `libsim.a`, `libqemu.a`, or both depending on whether the implementation is simulator-generic or QEMU-specific.

## Risks
Timing precision and epoch meaning are simulator-defined.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Moxie `Makefile.inc` places related objects in `libsim.a` or `libqemu.a`, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
