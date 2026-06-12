# Research: sources/valgrind/coregrind/m_gdbserver/regdef.h

## Purpose

`regdef.h` defines the register-description record used by Valgrind's gdbserver remote protocol and declares the API for installing a target register set.

## Important APIs/Data Structures

- `struct reg` contains `name`, protocol `offset` in bits, and transmitted `size` in bits.
- `set_register_cache(struct reg *regs, int n)` installs the active register description array and computes offsets.

## Control Flow

The header itself has no runtime control flow. Target initialization supplies a register definition array to `set_register_cache`; `regcache.c` then computes offsets and total register-packet size from the array.

## Dependencies

The file is self-contained and included by register-cache and target-low code. The actual register read/write behavior is implemented in `regcache.c` and target-specific `valgrind_fetch_register`/`valgrind_store_register`.

## Integration Points

Target-low files define architecture-specific `struct reg` arrays and XML descriptions. `regcache.c` uses the installed metadata to encode `g` packets, decode `G`/`P` writes, locate registers by name, and report expedited registers in stop replies.

## Risks

Register sizes and offsets must be byte-aligned as documented by the comments. Incorrect `name`, `size`, or ordering will break GDB register packets and XML feature descriptions. `name == NULL` pad entries must not be looked up by name.

## Test/Build Signals

Build signals include successful target-low initialization for each architecture. Runtime signals include GDB receiving correctly sized `g` packets, `P` writes addressing the intended register, and XML/register metadata staying consistent.
