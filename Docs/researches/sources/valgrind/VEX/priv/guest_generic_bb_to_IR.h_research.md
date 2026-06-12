# Research: sources/valgrind/VEX/priv/guest_generic_bb_to_IR.h

## Purpose

This header defines the generic contract between architecture-specific guest instruction disassemblers and the shared VEX basic-block-to-IR driver. It exposes the `DisResult` return structure, the `DisOneInstrFn` function type, and the `bb_to_IR` top-level conversion API.

## Important APIs/Data Structures

- `DisResult` describes the result of decoding one guest instruction. Its `len` field is mandatory, `whatNext` selects `Dis_StopHere` or `Dis_Continue`, `hint` can mark verbose instruction expansions, and `jk_StopHere` supplies the block-ending `IRJumpKind` when the decoder requires a stop.
- `DisOneInstrFn` is the architecture decoder signature. It appends IR to an existing `IRSB` for the instruction at `guest_code[delta]`, using guest IP and architecture/ABI/endness metadata.
- `bb_to_IR(...)` is the generic translation entry point. It returns an `IRSB` and fills guest extents, self-check count, instruction counts, and trace-chasing stats.

## Control Flow

The header itself has no runtime flow, but it defines a two-level flow. A guest front end implements `DisOneInstrFn` for one instruction. The generic `bb_to_IR` driver repeatedly calls that function, interprets `DisResult`, manages block termination, optional chasing, self-check setup, and caller preambles.

`Dis_StopHere` tells the generic driver that the current instruction must end the block and that `jk_StopHere` is meaningful. `Dis_Continue` lets the generic driver choose either to continue decoding or to stop for budget/trace reasons, in which case the generic driver points the block's `next` expression at the decoder-maintained guest IP.

## Dependencies

The header includes `libvex_basictypes.h` for scalar types, `libvex_ir.h` for `IRSB` and `IRJumpKind`, and `libvex.h` for architecture and ABI descriptors such as `VexArch`, `VexArchInfo`, `VexAbiInfo`, `VexGuestExtents`, and `VexRegisterUpdates`.

## Integration Points

Guest-specific `toIR.c` files include this header to implement instruction decoders. The generic driver includes it to call those decoders. Higher VEX entry points call `bb_to_IR`, providing callbacks for trace-chase permission, self-check decisions, and optional preamble generation, plus guest-state offsets for instruction pointer and code-modification metadata.

## Risks

- The API is strict about decoder behaviour that is documented mostly by comments and enforced in the implementation: decoders must append IR, must report sane instruction lengths, and must maintain guest IP updates.
- `jk_StopHere` is invalid except for `Dis_StopHere`; mismatches can terminate blocks with the wrong jump kind.
- The `bb_to_IR` parameter list is long and offset-heavy, so guest-state layout mistakes can surface as incorrect exits, self-check invalidations, or precise-memory-exception behaviour elsewhere.
- The header is intentionally shared by guest front ends and generic code, so changing the contract has broad impact.

## Test/Build Signals

Build failures in guest front ends are immediate signals for signature drift. Runtime signals include successful translation for every architecture using this API, correct instruction counts/extents from `bb_to_IR`, and front-end trace logs showing `Dis_Continue` and `Dis_StopHere` blocks ending with expected jump kinds.
