# Research: sources/newlib-cygwin/libgloss/microblaze/_interrupt_handler.S

## Purpose
Default MicroBlaze interrupt handler.

## Important APIs/Data Structures
Defines `_interrupt_handler`.

## Control Flow
Receives control from the interrupt vector and executes the default interrupt action.

## Dependencies
Depends on vector setup in CRT files and interrupt controller/platform configuration.

## Integration Points
Placeholder interrupt endpoint for standalone programs.

## Risks
Default handler may not acknowledge hardware interrupts, causing repeated entry. Applications needing interrupts must override it.

## Test/Build Signals
Interrupt vector should resolve; generated map should show `_interrupt_handler` in the linked image.
