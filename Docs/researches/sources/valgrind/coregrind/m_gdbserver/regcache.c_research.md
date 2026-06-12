# Research: sources/valgrind/coregrind/m_gdbserver/regcache.c

## Purpose

`regcache.c` implements register packet conversion and per-inferior register buffer management for Valgrind's gdbserver. It keeps enough local storage to format packets while delegating actual register values to Valgrind target-low fetch/store hooks.

## Important APIs/Data Structures

- `struct inferior_regcache_data` stores a byte buffer sized to the current target register set.
- Static `register_bytes`, `reg_defs`, and `num_registers` describe the active register packet layout.
- `set_register_cache` installs `struct reg` metadata, computes bit offsets, total byte length, and reallocates existing thread caches.
- `registers_to_string` fetches all registers and hex-encodes them.
- `registers_from_string` decodes a full packet into the current buffer.
- `supply_*` and `collect_*` call `valgrind_store_register` and `valgrind_fetch_register`.

## Control Flow

Target initialization calls `set_register_cache`, which walks the register array, assigns cumulative offsets, computes `register_bytes`, and recreates any already allocated inferior caches. `new_register_cache` allocates a zeroed buffer so un-fetched registers read as zero. During a `g` packet, `registers_to_string` fetches every register into the buffer and hexifies it. During `G` or `P`, decoding helpers translate hex strings and write through target-low storage functions.

## Dependencies

- `server.h` for globals such as `current_inferior`, `all_threads`, allocation, warnings, and conversion helpers.
- `regdef.h` for `struct reg`.
- Target-low APIs `valgrind_fetch_register` and `valgrind_store_register`.
- Inferior accessors from `inferiors.c`.

## Integration Points

`server.c` calls this file for remote `g`, `G`, and `P` packets and stop-reply expedited register fields. `inferiors.c` binds one cache to each `thread_info`. Target-low architecture files provide register definitions, XML descriptions, and register accessors.

## Risks

`registers_from_string` warns on wrong packet size but still decodes a truncated length, so callers must avoid assuming a full valid write happened. Variable-length stack arrays in single-register helpers depend on valid metadata. Reallocating caches during a register-set switch can discard previous buffer contents, which is intended for shadow-register enablement but risky if called unexpectedly.

## Test/Build Signals

Runtime signals include exact `registers_length` agreement with GDB's expected packet size, correct per-register fetch/store after selecting different threads, no stale caches after shadow-register activation, and clean error messages for malformed packet lengths.
