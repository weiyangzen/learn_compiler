# Research: sources/newlib-cygwin/libgloss/or1k/include/or1k-support.h

## Purpose
Declares the public OR1K support API and common memory-mapped register access macros.

## Important APIs/Data Structures
Defines `REG8`, `REG16`, `REG32`; handler function pointer types; interrupt, exception, SPR, UART, cache, MMU, timer, multicore, and synchronization function prototypes; and inline `or1k_mtspr`/`or1k_mfspr`.

## Control Flow
Header-only flow consists of volatile register access macros and inline assembly SPR access; all larger behaviors are implemented in the corresponding C/assembly files.

## Dependencies
Depends on `<stdint.h>` and OR1K inline assembly support.

## Integration Points
This is the main public include for applications using OR1K libgloss services and for runtime C sources sharing API declarations.

## Risks
Some documentation text mentions older macro names such as `SPR_TTMR_*` while implementation uses generated `OR1K_SPR_*` names. Volatile register macros trust caller-provided addresses.

## Test/Build Signals
Compile representative application code including this header and link against `libor1k.a`. Runtime tests should cover one API from each declared subsystem.
