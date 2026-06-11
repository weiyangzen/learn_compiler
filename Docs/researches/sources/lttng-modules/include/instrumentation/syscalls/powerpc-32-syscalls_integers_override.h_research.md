# Research: sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_integers_override.h

Source group: `group-007300-f9fa0f90fdd9`
Grouped report: `Docs/researches/groups/group-007300-f9fa0f90fdd9_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_integers_override.h`

Purpose: PowerPC 32-bit manual corrections for integer-syscall instrumentation, specifically where raw generated signatures are not sufficient.

Important symbols/configuration:
- `OVERRIDE_32_mmap2` replaces/generated a custom `SC_LTTNG_TRACEPOINT_EVENT(mmap2, ...)` that records the return value and six scalar arguments with stronger typing/formatting.
- `OVERRIDE_32_sync_file_range2` defines an endianness-sensitive custom tracepoint event.
- `__BYTE_ORDER` selects little-endian vs big-endian argument ordering for `sync_file_range2`.
- Under `CREATE_SYSCALL_TABLE`, it defines:
  - `OVERRIDE_TABLE_32_mmap` with `TRACE_SYSCALL_TABLE(mmap, mmap, 90, 6)`
  - `OVERRIDE_TABLE_32_mmap2` with `TRACE_SYSCALL_TABLE(mmap2, mmap2, 192, 6)`
  - `OVERRIDE_TABLE_32_sync_file_range2` with `TRACE_SYSCALL_TABLE(sync_file_range2, sync_file_range2, 308, 6)`

Dependencies:
- Included from `powerpc-32-syscalls_integers.h`.
- Uses LTTng tracepoint macros and endian macros from the build environment.

Integration role:
- Corrects ABI-sensitive syscalls whose 64-bit offsets/lengths must be reconstructed from 32-bit halves.
- `sync_file_range2` explicitly combines `offset_*` and `nbytes_*` halves into `loff_t` fields, making traces architecture-endianness aware instead of blindly positional.

Risks:
- Endianness branching is correctness-critical; the wrong branch would silently corrupt traced offsets and lengths.
- This file overrides both event definitions and table entries, so inconsistencies between override and generated files would directly affect trace ABI.
- `mmap` and `mmap2` being manually table-registered indicates generator output alone was not sufficient for PowerPC.

Study notes:
- This is the clearest example in the set of architecture-specific ABI repair logic.
- The use of `ctf_integer_hex` for `mmap2` return/address fields signals that those values are treated as addresses, not generic integers.
- When studying syscall tracing correctness, this file is higher value than the large generated headers because it shows where maintainers had to step in manually.
