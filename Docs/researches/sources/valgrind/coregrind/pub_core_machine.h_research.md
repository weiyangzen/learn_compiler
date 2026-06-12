# Research: sources/valgrind/coregrind/pub_core_machine.h

## Purpose
Declares machine and architecture-specific constants, guest register accessors, unwind-start setup, and host CPU capability detection.

## Important APIs/Data Structures
Defines ELF class/machine/endianness macros, guest register field macros, VEX state offsets, `VG_(get_FP)`, `VG_(set_IP)`, `VG_(set_SP)`, `VG_(get_UnwindStartRegs)`, `VG_(machine_get_hwcaps)`, cache info, and arch-specific feature globals/setters.

## Control Flow
Startup detects host capabilities and cache information before client signal state is installed. Runtime code gets/sets guest registers and prepares unwind register snapshots.

## Dependencies
Includes `pub_tool_machine.h` and `pub_core_basics.h`; heavily controlled by platform/architecture macros.

## Integration Points
Used by debuginfo, stacktrace, dispatcher, VEX setup, loader ELF checks, signal/syscall state fixups, and architecture assembly.

## Risks
Wrong register field macros or offsets corrupt guest state. CPU feature globals may be used before initialization. ELF macros must match the active platform.

## Test/Build Signals
Cross-architecture builds are essential. Runtime tests should verify CPU feature detection, guest IP/SP/FP accessors, unwind starts, and ELF loader compatibility.
