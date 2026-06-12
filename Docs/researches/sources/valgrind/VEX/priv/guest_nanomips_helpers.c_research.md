# Research: sources/valgrind/VEX/priv/guest_nanomips_helpers.c

## Purpose

This file implements the nanoMIPS guest helper side for VEX. It defines the guest-state layout metadata used by VEX clients and implements the dirty helper for nanoMIPS `rdhwr`. The file is small but critical because it binds the nanoMIPS frontend to `VexGuestMIPS32State` and supplies host-executed behavior for an instruction that may read hardware state.

## Important APIs and Data Structures

- `ALWAYSDEFD32(field)` builds `VexGuestLayout` always-defined descriptors from `VexGuestMIPS32State` field offsets and sizes.
- `nanomipsGuest_layout` describes the total guest state size, stack pointer (`guest_r29`), frame pointer (`guest_r30`), instruction pointer (`guest_PC`), and always-defined fields.
- The always-defined fields are `guest_r0`, `guest_r1`, `guest_EMNOTE`, `guest_CMSTART`, `guest_CMLEN`, `guest_r29`, `guest_r31`, and `guest_ULR`.
- `ASM_VOLATILE_RDHWR(opcode)` emits a raw nanoMIPS instruction word to read a hardware register into register `t4`.
- `nanomips_dirtyhelper_rdhwr(UInt rd)` switches on `rd` values 0 through 3 and returns the corresponding hardware result on nanoMIPS hosts; on other hosts it returns zero.

## Control Flow

Initialization is static: `nanomipsGuest_layout` is constructed at compile time from `VexGuestMIPS32State` offsets. The only runtime helper is `nanomips_dirtyhelper_rdhwr`. When built for `__nanomips__`, it initializes a register variable bound to `t4`, dispatches on `rd`, emits one of four inline-assembly `rdhwr` encodings, asserts for unsupported selectors, and returns the value. When not built for `__nanomips__`, the helper bypasses assembly and returns `0`.

## Dependencies

- `libvex_guest_mips32.h` supplies `VexGuestMIPS32State`.
- `libvex_ir.h`, `libvex.h`, `main_util.h`, and `main_globals.h` supply VEX infrastructure, `vassert`, and global helper context.
- `guest_generic_bb_to_IR.h` and `guest_nanomips_defs.h` keep this implementation aligned with the frontend declaration and guest layout interface.
- Host compiler support for GNU inline assembly is required for real `rdhwr` execution.

## Integration Points

`nanomipsGuest_layout` is consumed by VEX instrumentation and tools that need to understand guest-state offsets, the instruction pointer, and always-defined fields. `nanomips_dirtyhelper_rdhwr` is intended to be emitted by the nanoMIPS translator when decoding `rdhwr` instructions. Its behavior is host-dependent: on a nanoMIPS host it reads real hardware state, while cross-host builds use a deterministic zero fallback.

## Risks

- The inline assembly embeds a raw instruction word and assumes the compiler/register ABI accepts `t4` binding; this is fragile across compiler, assembler, or ABI changes.
- Unsupported `rd` selectors assert only on `__nanomips__` builds; non-nanoMIPS builds return zero for all selectors, which may hide unsupported-instruction coverage gaps.
- The layout marks only eight fields always-defined; missing metadata can affect Memcheck false positives, while overly broad metadata can mask uninitialized guest state.
- The file depends on `VexGuestMIPS32State` field names and sizes; any guest-state structure evolution must be mirrored here.

## Test and Build Signals

Compile tests should cover both nanoMIPS and non-nanoMIPS host configurations because the helper has target-specific assembly and fallback code. Link tests should verify that `guest_nanomips_defs.h` declarations are satisfied. Runtime tests should include guest-state initialization/instrumentation checks for `nanomipsGuest_layout`, `rdhwr` selector coverage for selectors 0 through 3, and negative tests for unsupported selectors on native nanoMIPS builds.
