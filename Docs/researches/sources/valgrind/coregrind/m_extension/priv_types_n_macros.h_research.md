# Research: sources/valgrind/coregrind/m_extension/priv_types_n_macros.h

## Purpose

`priv_types_n_macros.h` provides helper macros for extension handlers to notify Valgrind tools about guest register and memory reads/writes while directly executing host instructions on behalf of the guest.

## Important APIs/Data Structures

- `PRE_REG_READ` and `POST_REG_WRITE` call tool tracking hooks with offsets into `VexGuestArchState`.
- `PRE_MEM_READ`, `PRE_MEM_WRITE`, and `POST_MEM_WRITE` call the tool dictionary's memory-access hooks.
- `REG_READ` wraps a full-register tracked read from `tst->arch.vex.guest_<reg>`.
- All hooks use `Vg_CoreSysCall` as the access origin and the current `ThreadState` TID.

## Control Flow

Each macro checks whether the corresponding `VG_(tdict)` callback is installed. If present, it computes the register offset or passes the memory range to the tool before or after the extension handler performs the operation. If the tool does not request that hook, the macro compiles to a cheap conditional.

## Dependencies

- `pub_core_basics.h` for `Addr`.
- `pub_core_libcprint.h`, `pub_core_signals.h`, and `pub_core_tooliface.h` for Valgrind core/tool interfaces.
- `VexGuestArchState` layout through `ThreadState`.
- Tool dictionary callbacks in `VG_(tdict)`.

## Integration Points

`extension-s390x.c` uses these macros around parameter blocks, tensor buffers, crypto operands, output buffers, and guest register state. The macros are the bridge that lets architecture-specific inline assembly remain visible to Memcheck-like tools.

## Risks

Wrong offsets, lengths, or pre/post ordering can create false positives, missed undefined-memory reports, or incorrect addressability tracking. The macros also assume that `guest_<reg>` fields are laid out contiguously when callers compute register offsets.

## Test/Build Signals

Build signals include successful compilation with tools that do and do not provide tracking callbacks. Runtime signals include expected tool diagnostics for extension operand reads, no missing write notifications for extension outputs, and stable behavior when callbacks are NULL.
