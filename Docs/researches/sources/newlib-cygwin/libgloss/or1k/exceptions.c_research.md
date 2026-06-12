# Research: sources/newlib-cygwin/libgloss/or1k/exceptions.c

## Purpose
Owns the C-side OR1K exception handler table and registration helper.

## Important APIs/Data Structures
Defines `_or1k_exception_handler_table` as either a table or multicore table pointer. Exports `or1k_exception_handler_add(int id, or1k_exception_handler_fptr handler)`.

## Control Flow
Registration subtracts 2 from the architectural exception id because vector 0 and reset are not table entries, then stores the handler in the current core's table or the global table.

## Dependencies
Depends on `or1k-support.h` for the handler type and `or1k-internals.h` for table typedefs and multicore helpers.

## Integration Points
Used by `timer.c`, application code, and support initialization to populate the table consumed by `exceptions-asm.S`.

## Risks
No bounds checking is performed; invalid IDs can write outside the table. Multicore mode assumes `_or1k_exception_handler_table` has already been allocated by `_or1k_init`.

## Test/Build Signals
Unit-style target tests should register valid handlers for timer and interrupt exceptions and negative tests should guard against invalid IDs at caller level.
