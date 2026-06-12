# Research: sources/valgrind/VEX/priv/guest_nanomips_defs.h

## Purpose

This header is the private VEX interface for the nanoMIPS guest frontend. It exposes the single-instruction disassembler entry point, the nanoMIPS guest-state layout used by VEX instrumentation, and the dirty helper used for the nanoMIPS `rdhwr` instruction. It is intended for internal use by the guest nanoMIPS implementation rather than by external clients.

## Important APIs and Data Structures

- `MIPS_IEND` selects `Iend_LE` when `_MIPSEL` is defined and `Iend_BE` otherwise, providing the target endianness constant used by nanoMIPS translation code.
- `disInstr_nanoMIPS(...)` has the standard `DisOneInstrFn` shape and translates one nanoMIPS instruction at `guest_code + delta` into an `IRSB`.
- `nanomipsGuest_layout` is the exported `VexGuestLayout` describing offsets and always-defined portions of `VexGuestMIPS32State` for this guest.
- `nanomips_dirtyhelper_rdhwr(UInt rd)` is an exported host-code helper returning a hardware-register value for selected `rdhwr` selectors.

## Control Flow

The header has no executable control flow. It establishes compile-time configuration through the `_MIPSEL` endianness branch and then declares the functions and layout implemented by the companion nanoMIPS helper and translator source files. Consumers include this file to call `disInstr_nanoMIPS`, to register or inspect `nanomipsGuest_layout`, and to emit helper calls for `nanomips_dirtyhelper_rdhwr`.

## Dependencies

- `libvex_basictypes.h` supplies VEX scalar types such as `UInt`, `HWord`, `Addr`, `Bool`, and `VexEndness`.
- `guest_generic_bb_to_IR.h` supplies `DisResult`, `IRSB`, and the frontend disassembly contract referenced by `disInstr_nanoMIPS`.
- `common_nanomips_defs.h` supplies nanoMIPS opcode and encoding definitions used by the implementation side.

## Integration Points

This header connects the generic VEX block translator to the nanoMIPS frontend through `disInstr_nanoMIPS`. It connects Memcheck/instrumentation state handling to nanoMIPS through `nanomipsGuest_layout`. It also provides the symbol declaration that lets translated IR call `nanomips_dirtyhelper_rdhwr` as a dirty helper when an instruction cannot be represented as pure IR.

## Risks

- The endianness choice is preprocessor-driven; building without the expected `_MIPSEL` or `_MIPSEB` environment could silently choose big-endian behavior.
- `nanomipsGuest_layout` is tied to `VexGuestMIPS32State`; any MIPS32 guest-state layout change requires matching updates in the implementation.
- Helper signature changes would require updates in the translator that emits helper calls and in any declaration users.

## Test and Build Signals

Build signals are primarily compile/link checks: `guest_nanomips_toIR.c` must match the declared `disInstr_nanoMIPS` signature, and `guest_nanomips_helpers.c` must define `nanomipsGuest_layout` and `nanomips_dirtyhelper_rdhwr`. Runtime confidence comes from nanoMIPS translation tests that exercise mixed 16/32/48-bit instruction decoding, endianness-specific instruction loads, guest-state layout use by instrumentation, and `rdhwr` helper calls on both nanoMIPS and non-nanoMIPS host builds.
