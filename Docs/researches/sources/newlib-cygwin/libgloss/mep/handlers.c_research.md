# Research: sources/newlib-cygwin/libgloss/mep/handlers.c

## Purpose
Default MeP exception and interrupt handlers.

## Important APIs/Data Structures
Defines `_handler_NMI`, `_handler_RI`, `_handler_ZDIV`, `_handler_BRK`, `_handler_SWI`, `_handler_DEBUG`, `_handler_DSP`, `_handler_COP`, and `_handler_INT0` through `_handler_INT31`.

## Control Flow
Each handler is a default function body, typically a placeholder loop/return path for unhandled traps and interrupts.

## Dependencies
Depends on vector table entries in `sim-crt0.S` that jump to these names.

## Integration Points
Provides weak/default-style endpoints for exception and interrupt vectors unless applications override them.

## Risks
Unhandled interrupts may spin or return without clearing hardware state. Applications requiring real interrupt service must replace these handlers.

## Test/Build Signals
Vector table links should resolve every `_handler_*` symbol. Trap injection can verify that each vector reaches its named handler.
