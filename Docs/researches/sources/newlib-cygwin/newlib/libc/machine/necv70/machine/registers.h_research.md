# Research: sources/newlib-cygwin/newlib/libc/machine/necv70/machine/registers.h

## Purpose

`registers.h` defines a C bitfield view of the NEC V70 TKCW control word.

## Important APIs and Data Structures

The main data structure is `v60_tkcw_type`, with fields for two-bit floating-point rounding control, one-bit integer rounding, five floating-point trap bits, `otm`, `att`, and reserved fields.

## Control Flow

The header contains no executable control flow; including code can declare or interpret TKCW values through the bitfield layout.

## Dependencies

It depends on the compiler's bitfield allocation rules matching the intended V70 control word layout and on users including it only in target-specific code.

## Integration Points

It is a machine header for code that needs to inspect or construct V70 control register values, likely near fenv or low-level math support.

## Risks

C bitfield layout is implementation-defined, so cross-compiler or endian changes can reinterpret the control word. Reserved fields should be preserved by code that modifies individual settings.

## Test and Build Signals

Build signals are successful inclusion in NEC V70 target code. Tests should validate bit encodings against assembler or hardware reads of the TKCW register.
