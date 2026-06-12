# Research: sources/newlib-cygwin/libgloss/rl78/write.c

## Purpose
Implements RL78 `_write` with a UART-style fallback and an optional raw simulator syscall path.

## Important APIs/Data Structures
Important functions include `_write`, `init_uart0`, `tputc`. It defines byte/halfword MMIO helpers `s8`, `s16`, port macros `P`, `PM`, and serial registers such as `PER0`, `SMR00`, `SCR00`, `SDR00`, plus `_SYS_write`.

## Control Flow
The first output initializes serial hardware state, `tputc` sends individual characters through MMIO polling, and `_write` emits the buffer while using `_SYS_write` when the simulator write path is present.

## Dependencies
Depends on RL78 serial register addresses, the raw `__SYS_write` veneer from `swrite.S`, and newlib's `_write` hook.

## Integration Points
Built into RL78 `libsim.a` and exposed via weak alias `write`.

## Risks
Hard-coded MMIO addresses and polling can hang on mismatched hardware. Dual simulator/UART paths must agree on return counts.

## Test/Build Signals
Simulator stdout tests and hardware UART smoke output validate this file.
