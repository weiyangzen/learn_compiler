# Research: sources/valgrind/coregrind/m_gdbserver/regcache.h

## Purpose

`regcache.h` declares the embedded gdbserver's register-cache API. In Valgrind this is a thin compatibility layer: values are fetched from and stored to VEX guest state directly, while small per-thread buffers support packet conversion.

## Important APIs/Data Structures

- Cache lifetime: `new_register_cache`, `free_register_cache`.
- Whole-register-packet conversion: `registers_to_string`, `registers_from_string`, `registers_length`.
- Metadata lookup: `find_register_by_number`, `register_size`, `find_regno`.
- Register access: `supply_register`, `supply_register_from_string`, `supply_register_by_name`, `collect_register`, `collect_register_as_string`, `collect_register_by_name`.
- `gdbserver_expedite_regs` lists register names to include in stop replies.

## Control Flow

Callers allocate a cache per inferior, install target metadata through `set_register_cache`, and use conversion helpers while handling remote packets. Fetch/collect paths read current target registers; supply paths write register values into the Valgrind target state.

## Dependencies

- `struct inferior_list_entry` from gdbserver list management.
- `struct reg` from `regdef.h`.
- Conversion helpers and target-low register access are implemented outside this header.

## Integration Points

`inferiors.c` allocates and frees per-thread caches. `server.c` uses this API for `g`, `G`, and `P` packets and stop-reply expedited registers. Architecture-specific target-low code installs the register definitions and supplies `gdbserver_expedite_regs`.

## Risks

Despite the name, this is not an isolation layer: writes go directly to guest state. Packet length mismatches, stale metadata, or wrong register names can desynchronize GDB and Valgrind. Register changes are only safe for selected thread states, enforced by `server.c`.

## Test/Build Signals

Runtime signals include correct full-register reads/writes, successful single-register `P` updates, and expedited stop replies containing valid register fields. Build signals include no prototype mismatch with target-low code across architectures.
