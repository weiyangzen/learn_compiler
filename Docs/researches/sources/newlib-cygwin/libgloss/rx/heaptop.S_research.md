# Research: sources/newlib-cygwin/libgloss/rx/heaptop.S

## Purpose
This file provides the RX `_set_heaptop` syscall veneer used by the RX `sbrk` implementation to tell the monitor the current heap top.

## Important APIs/Data Structures
It defines `SYS__set_heaptop 11` locally and uses `S(_set_heaptop)` to export `___set_heaptop` plus weak `__set_heaptop` according to the macro naming rules.

## Control Flow
The generated body moves syscall number 11 into `r5`, executes `int #255`, and returns. The heap pointer argument is passed through the normal RX argument register.

## Dependencies
It includes `rxsys.h` but overrides the syscall-number mapping locally because `_set_heaptop` is not drawn from the normal `syscall.h` naming pattern.

## Integration Points
`rx/sbrk.c` calls `__set_heaptop(heap)` after every heap adjustment, so this wrapper synchronizes allocator state with the host or simulator.

## Risks
If the monitor does not implement syscall 11, heap growth still advances locally but external heap tracking will be wrong. The unusual underscore layering can also be easy to misread when overriding symbols.

## Test/Build Signals
Build signals are correct macro expansion and link resolution for `__set_heaptop`. Runtime tests should allocate with `malloc` or `_sbrk` and confirm the monitor sees heap-top updates.
