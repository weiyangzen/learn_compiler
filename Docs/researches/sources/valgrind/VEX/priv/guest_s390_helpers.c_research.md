# Research: sources/valgrind/VEX/priv/guest_s390_helpers.c

## Purpose

`guest_s390_helpers.c` is the S390X helper implementation file for Valgrind VEX. It supplies guest-state initialization and layout metadata, helper functions used by translated S390X instructions, condition-code calculation, condition specialization, and selected native S390X instruction execution wrappers that cannot be represented directly in portable IR.

The file divides into several responsibilities:

- Initialize `VexGuestS390XState` and describe its layout to the VEX core.
- Decide whether updates to guest-state ranges require precise memory exceptions.
- Implement dirty helpers for instructions with side effects outside pure IR, including `EX`, clock instructions, Unicode conversion stores, and vector operations.
- Implement clean helpers for Unicode conversions, decimal/binary conversion, ECAG, PFPO validation, and condition-code/condition-mask calculation.
- Provide `guest_s390x_spechelper`, which replaces selected calls to `s390_calculate_cond` and `s390_calculate_cc` with cheaper IR expressions when operands are compile-time constants.

## Important APIs and Data Structures

- `LibVEX_GuestS390X_initialise(VexGuestS390XState *state)` clears an S390X guest state and sets `guest_EMNOTE` to `EmNote_NONE`.
- `guest_s390x_state_requires_precise_mem_exns(Int minoff, Int maxoff, VexRegisterUpdates pxControl)` checks overlap with guest `SP`, `LR`, `FP`, and `IA` state ranges. It returns conservatively when precise memory exceptions are needed.
- `s390xGuest_layout` is the exported `VexGuestLayout` for S390X. It declares total state size, stack/frame/instruction pointer offsets and sizes, and eight always-defined state ranges.
- Dirty helpers:
  - `s390x_dirtyhelper_EX(ULong torun, Addr64 addr)` records `last_execute_target` and `guest_IA_rel_base` for S390X `EXecute`.
  - `s390x_dirtyhelper_STCK`, `s390x_dirtyhelper_STCKE`, and `s390x_dirtyhelper_STCKF` execute S390X clock instructions on native S390X builds and return condition code `3` on non-S390X builds.
  - `s390x_dirtyhelper_CUxy(UChar *address, ULong data, ULong num_bytes)` stores one to four low-order bytes of a conversion result in big-endian byte order.
  - `s390x_dirtyhelper_vec_op(VexGuestS390XState *guest_state, const ULong serialized)` reconstructs and executes selected vector instructions using serialized `s390x_vec_op_details_t`.
- Unicode clean helpers encode multiple return values into a single `ULong`:
  - `s390_do_cu21` converts UTF-16 to UTF-8 and reports output bytes, output length, and invalid low-surrogate status.
  - `s390_do_cu24` converts UTF-16 to UTF-32 and reports invalid low-surrogate status.
  - `s390_do_cu42` converts UTF-32 to UTF-16 and reports invalid character status.
  - `s390_do_cu41` converts UTF-32 to UTF-8 and reports invalid character status.
  - `s390_do_cu12_cu14_helper1`, `s390_do_cu12_helper2`, and `s390_do_cu14_helper2` validate/decode UTF-8 for CU12 and CU14 paths.
- Native-instruction clean helpers:
  - `s390_do_cvb`, `s390_do_cvd`, and `s390_do_ecag` wrap CVB, CVD, and ECAG on native S390X; non-S390X fallbacks return zero.
  - `s390_do_pfpo(UInt gpr0)` validates PFPO rounding mode and operand types and returns either `EmNote_NONE` or an S390X emulation-failure code.
- Condition helpers:
  - `s390_calculate_cc(ULong cc_op, ULong cc_dep1, ULong cc_dep2, ULong cc_ndep)` maps `S390_CC_OP_*` thunk operations to the two-bit S390X condition code.
  - `s390_calculate_cond(ULong mask, ULong op, ULong dep1, ULong dep2, ULong ndep)` computes `s390_calculate_cc`, then tests it against a branch mask.
  - `guest_s390x_spechelper(...)` recognizes selected helper names and returns optimized VEX IR expressions.
- Internal data structures and macros:
  - `ALWAYSDEFD(field)` builds `VexGuestLayout` offset/size entries.
  - `union s390x_F64` and `union s390x_F128` reinterpret raw integer bit patterns as floating-point values for native condition-code helpers.
  - `s390_bfp_round_t` and `s390_dfp_round_t` are decoded from VEX `IRRoundingMode` values.
  - `S390_CC_FOR_*` macro families centralize inline assembly sequences for integer, BFP, DFP, conversion, test-data-class, carry, borrow, and 128-bit condition-code reconstruction.
  - The vector helper constructs a six-byte instruction through a union of VRR/VRRd/VRRc/VRRa/VRIe bitfield layouts plus raw bytes.

## Control Flow

Initialization and layout flow is direct: the initializer zeroes the guest state, while `s390xGuest_layout` statically publishes guest-state offsets to the VEX dispatcher and tools such as Memcheck. `guest_s390x_state_requires_precise_mem_exns` performs range-overlap checks in order: stack pointer first, then link register, frame pointer, and instruction address. With `VexRegUpdSpAtMemAccess`, the function can return false after proving no stack-pointer overlap.

Unicode helper flow is table-free and branch driven. Each conversion helper first classifies the input scalar or leading byte, then computes encoded output bytes with bit extraction and shifts. Helpers pack status fields into the low bits of an `ULong`; callers must unpack the same layout described in the comments. For CU12/CU14, helper1 validates the leading UTF-8 byte and reports the needed source length, while helper2 consumes the actual bytes, performs optional strict ETF-3 validation, and emits UTF-16 or UTF-32 output depending on `is_cu12`.

Condition-code flow has two tiers. On native S390X (`VGA_s390x`), `s390_calculate_cc` switches on `S390_CC_OP_*` and either computes simple cases in C or replays an equivalent S390X instruction with inline assembly, then extracts the condition code with `ipm` and `psw >> 28`. For ternary add/subtract and 128-bit floating operations, it reconstructs original thunk operands from XOR-packed dependency fields before replaying the instruction. On non-S390X builds, unsupported cases fall through to `vpanic("s390_calculate_cc")`.

`s390_calculate_cond` is a thin wrapper around `s390_calculate_cc`; it treats mask bit positions as condition-code selectors and returns a non-boolean nonzero value when selected. `guest_s390x_spechelper` can bypass both helper calls. It first checks function name and arity, requires constant `cond` and/or `cc_op`, and then returns equivalent IR for signed/unsigned compare, load-and-test, bitwise operations, insert-character-mask, test-under-mask, unsigned add/subtract, and `S390_CC_OP_SET`. If no specialization matches, it returns `NULL` so the normal helper call remains.

The vector dirty helper only has a real implementation on native S390X. It deserializes operation details, fills a six-byte instruction template for the selected vector opcode format, loads source vector registers from guest state, executes the instruction via `ex`, conditionally stores the destination vector back unless the operation is read-only, and returns the extracted condition code.

## Dependencies

The file depends on VEX public and private headers for basic types, guest-state layout, IR construction, helper declarations, S390X opcode metadata, and global execution state:

- `libvex_basictypes.h`, `libvex_emnote.h`, `libvex_guest_s390x.h`, `libvex_ir.h`, `libvex.h`, and `libvex_s390x_common.h`.
- `main_util.h`, `main_globals.h`, and `guest_generic_bb_to_IR.h`.
- `guest_s390_defs.h` for S390X helper declarations, condition-code operation constants, vector operation detail types, and related interfaces.
- `s390_defs.h` for BFP and DFP rounding-mode enumerations.

Native functionality depends heavily on `VGA_s390x`. When that macro is present, the file uses S390X inline assembly, S390X floating-point/vector registers, instruction encodings via `.insn`, and vector helper macros such as `VL` and `VST`. When absent, some helpers provide benign stubs while `s390_calculate_cc` retains only portable C cases before panicking on unsupported native-only operations.

## Integration Points

- `LibVEX_GuestS390X_initialise` is declared in `pub/libvex_guest_s390x.h` for users that create S390X guest-state objects.
- `s390xGuest_layout` and `guest_s390x_spechelper` are registered from the S390X architecture case in `priv/main_main.c`, making them part of translation setup.
- Helper declarations are centralized in `priv/guest_s390_defs.h`; the S390X translator emits calls to these helpers from `priv/guest_s390_toIR.c`.
- `s390_calculate_cc` and `s390_calculate_cond` implement the delayed condition-code thunk contract used by the translator. Their `cc_dep1`, `cc_dep2`, and `cc_ndep` packing must stay synchronized with the translator-side thunk writers.
- Unicode helpers integrate with converted-string instruction lowering. Their packed return layouts are ABI contracts between generated IR and C helpers.
- `s390x_dirtyhelper_EX` updates globals used by translated `EXecute` handling, so it is tied to instruction-address relative-base tracking.
- `s390x_dirtyhelper_vec_op` integrates with vector instruction lowering by accepting serialized operation descriptors instead of exposing a large helper surface per vector instruction.

## Risks

- Inline assembly replay is architecture-sensitive. Register constraints, clobber lists, `.insn` encodings, and condition-code extraction must match the real S390X instruction semantics exactly.
- Several non-S390X fallbacks return fixed values or zero. These are useful for cross-buildability but are not semantic emulation for code paths that should only execute on native S390X.
- The packed `ULong` return formats for Unicode helpers are easy to misuse. A shift or field-width mismatch in translator code would silently corrupt converted bytes, lengths, or invalid-character flags.
- Surrogate and UTF-8 validity handling differs based on `etf3_and_m3_is_1`. Changes must preserve the distinction between permissive and strict modes.
- `guest_s390x_spechelper` optimizations must be bit-for-bit equivalent to `s390_calculate_cc` and `s390_calculate_cond`. Incorrect constant-mask handling can produce wrong branch behavior, while over-broad IR comparisons can reintroduce Memcheck false positives that the special cases intentionally avoid.
- 128-bit BFP/DFP helpers reconstruct split operands with XOR dependency packing. This is tightly coupled to translator comments and thunk construction.
- Vector instruction generation uses C bitfields plus raw instruction bytes. Bitfield layout, endianness, and opcode-format assumptions are critical and should be treated as target-specific implementation details.
- Guest layout `alwaysDefd` entries directly affect definedness tracking. Adding or moving fields in `VexGuestS390XState` without updating layout metadata can cause incorrect tool behavior.

## Test and Build Signals

- The source is included in the VEX S390X build path as `priv/guest_s390_helpers.c`, alongside `priv/guest_s390_toIR.c`.
- Compilation should cover both native S390X and non-S390X configurations because many helpers are conditional on `VGA_s390x`.
- Native S390X build coverage is especially important for inline assembly syntax, register constraints, vector clobbers, and `.insn` encodings.
- Translator tests should exercise condition-code operations through both helper-call and spechelper-specialized paths. High-value cases include signed and unsigned compare, load-and-test, test-under-mask 8/16, insert-character-mask, unsigned add/subtract, and `S390_CC_OP_SET`.
- Unicode conversion tests should cover valid BMP characters, surrogate pairs, invalid low surrogates, invalid UTF-32 ranges, strict UTF-8 validation, and CU12/CU14 differences.
- Vector helper tests should cover every `S390_VEC_OP_*` case represented in the opcode table, both read-only and destination-writing behavior, and condition-code results.
- Decimal/binary, ECAG, clock, PFPO, BFP, and DFP helpers need native S390X execution tests because non-S390X stubs do not validate semantics.
