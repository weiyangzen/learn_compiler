# Research: sources/newlib-cygwin/libgloss/microblaze/crt0.S

## Purpose
Standalone MicroBlaze startup with full vector map.

## Important APIs/Data Structures
Exports `_start`, `_start1`, `_exit`, and vector labels for software exception, interrupt, and hardware exception.

## Control Flow
Reset vector branches to `_start1`; vectors branch to default handlers. `_start1` sets small-data anchors and stack, calls `_crtinit`, then calls `exit` with `main`'s return value. `_exit` branches to address zero.

## Dependencies
Depends on `_crtinit`, `exit`, `_exception_handler`, `_interrupt_handler`, `_hw_exception_handler`, and linker symbols `_SDA_BASE_`, `_SDA2_BASE_`, `_stack`.

## Integration Points
Default CRT for standalone executable images.

## Risks
Vector placement sections must match linker script. Branching to zero on `_exit` is board/debugger dependent.

## Test/Build Signals
Boot should enter `_start1`, clear BSS via `_crtinit`, and reach `main`; map should include vector sections.
