# Research: sources/newlib-cygwin/libgloss/m68k/cf-isrs.c

## Purpose

Generates default ColdFire interrupt service routines and weak aliases for vector-table entries.

## Important APIs and Data Structures

Defines `ISR_DEFINE(NAME)` and conditional blocks selected by `-DL_<name>`. Emits handlers such as `__access_error`, `__address_error`, `__illegal_instruction`, and alias sets for generic interrupts, traps, FP exceptions, unimplemented opcodes, and breakpoint/debug interrupts.

## Control Flow

For each requested object variant, preprocessing selects one handler family. The primary handler loops forever executing `halt`; alias macros create weak symbol aliases for many vector names.

## Dependencies

Depends on GCC `interrupt_handler` attribute, weak alias support, and Makefile rules compiling the file once per `CF_ISRS` entry with the matching `L_` macro.

## Integration Points

Complements `cf-isv.S`, whose vector table references these `__...` symbols. User code can override weak aliases by defining stronger handlers.

## Risks

If a vector symbol is missing, linking the vector table fails. Default handlers intentionally stop execution, so production firmware must override expected interrupts.

## Test and Build Signals

Signals include generated `cf-*.o` objects for every `CF_ISRS` family and a linkable `libcf.a` with all vector names resolved.
