# Research: sources/valgrind/VEX/priv/guest_s390_defs.h

## Purpose

This private header declares the s390x VEX front-end interfaces, helper prototypes, condition-code operation encoding, special-instruction constants, vector-helper packing format, and assembler encoding macros needed by the s390 guest implementation. It is the shared contract between the s390 decoder, helper implementation, optimizer hooks, and guest-state layout code.

The file is declaration-heavy: it does not implement behavior, but it defines many constants and data layouts that must remain stable for helper calls and lazy condition-code calculation.

## Important APIs/Data Structures

- `disInstr_S390(...)`: architecture-specific instruction-to-IR entry point matching the generic `DisOneInstrFn` shape.
- `guest_s390x_spechelper(...)`: optimizer hook for specializing helper calls.
- `guest_s390x_state_requires_precise_mem_exns(...)`: guest-state precision policy hook.
- `s390xGuest_layout`: exported `VexGuestLayout` for s390x guest-state metadata.
- `S390X_GUEST_OFFSET(x)`: convenience macro using `offsetof(VexGuestS390XState, x)`.
- Dirty and clean helper prototypes:
  - Execution and clock helpers: `s390x_dirtyhelper_EX`, `s390x_dirtyhelper_STCK`, `s390x_dirtyhelper_STCKF`, `s390x_dirtyhelper_STCKE`.
  - Conversion helpers: `s390x_dirtyhelper_CUxy`, `s390_do_cu12_cu14_helper1`, `s390_do_cu12_helper2`, `s390_do_cu14_helper2`, `s390_do_cu21`, `s390_do_cu24`, `s390_do_cu41`, `s390_do_cu42`, `s390_do_cvb`, and `s390_do_cvd`.
  - Facility/operation helpers: `s390x_dirtyhelper_vec_op`, `s390_do_ecag`, and `s390_do_pfpo`.
- `S390_CC_OP_*` enum: identifies lazy condition-code calculation thunks for bitwise ops, comparisons, signed/unsigned arithmetic, shifts, floating-point and decimal-floating-point results/conversions/tests, PFPO, multiply, and direct CC set.
- `s390_calculate_cc` and `s390_calculate_cond`: condition-code helper entry points using `cc_op`, dependencies, and masks.
- `S390_SPECIAL_OP_PREAMBLE_SIZE` and `S390_SPECIAL_OP_SIZE`: sizes for special instruction handling.
- `last_execute_target` and `guest_IA_rel_base`: external state for `EX` helper and relative addressing while processing execute.
- `s390x_vec_op_t`: enum of vector helper operations, with ordering intended to be append-only before `S390_VEC_OP_LAST`.
- `s390x_vec_op_details_t`: packed `ULong` union carrying vector operation id, vector register operands, instruction modifier fields, an immediate field, a read-only flag, and reserved bits. A static assertion requires it to be exactly `sizeof(ULong)`.
- Opcode encoding macros `VRX_VXBD`, `VRR_VVVMM`, `VL`, `VST`, `VPKS`, and `VPKLS` for assembler forms not generally available.

## Control Flow

The file itself has no executable control flow. It defines control contracts used elsewhere:

- s390 instruction translation flows through `disInstr_S390`.
- Generated IR can call declared helper functions for complex instructions, time/clock instructions, conversions, vector operations, and PFPO behavior.
- Lazy condition-code calculation flows by storing an `S390_CC_OP_*` selector plus up to three dependency values, then later calling `s390_calculate_cc` or `s390_calculate_cond`.
- Vector operations flow through one generic dirty helper, `s390x_dirtyhelper_vec_op`, with operation details serialized into `s390x_vec_op_details_t.serialized`.

The large thunk-layout table documents how each `S390_CC_OP_*` interprets `cc_dep1`, `cc_dep2`, and `cc_ndep`, including signed/zero-extended integer values, binary floating-point values, decimal floating-point values, high/low halves of 128-bit values, rounding modes, and test classes/groups.

## Dependencies

- `libvex_basictypes.h` supplies scalar types and `offsetof`.
- `guest_generic_bb_to_IR.h` supplies `DisResult` and the generic disassembly contract.
- `libvex_guest_s390x.h` supplies `VexGuestS390XState`.
- `main_util.h` supplies `STATIC_ASSERT`.
- The opcode encoding macros depend on assembler support for `.short` and `.int` directives with the generated instruction bit patterns.

## Integration Points

- The s390 decoder must use the same `S390_CC_OP_*` values as the helper implementation. The enum numeric values are part of the lazy CC ABI between emitted IR and helper code.
- `s390x_vec_op_details_t` is the packed ABI between decoder-generated calls and `s390x_dirtyhelper_vec_op`.
- `S390X_GUEST_OFFSET` and `s390xGuest_layout` connect instruction translation to `VexGuestS390XState` layout.
- Special instruction constants coordinate decoder recognition of Valgrind-specific instruction sequences.
- `last_execute_target` and `guest_IA_rel_base` provide shared state for `EX` instruction handling.
- `VL`, `VST`, `VPKS`, and `VPKLS` macros support helper implementations that need to emit instructions unavailable through ordinary assembler mnemonics.

## Risks

- The `S390_CC_OP_*` ordering and numeric values must remain stable. Reordering would change the meaning of already-emitted lazy condition-code selectors.
- The vector operation enum explicitly warns to append before `S390_VEC_OP_LAST`; changing order can break packed helper dispatch.
- `s390x_vec_op_details_t` uses C bitfields inside a union. The static size check confirms total size, but bitfield layout is compiler-ABI-sensitive and must match all code that serializes/deserializes it.
- The thunk-layout table is a correctness contract. If decoder code stores dependencies with the wrong signedness, width, or high/low ordering, condition-code results can be wrong long after the original instruction was translated.
- External mutable state for `EX` handling can be fragile in reentrant or concurrent contexts if not managed carefully by the implementation.
- Assembler macro encodings are string-built hexadecimal instruction forms; typo-level changes produce valid-looking but incorrect machine instructions.

## Test/Build Signals

- Build failures should catch missing helper implementations, missing guest-state fields, or failure of `STATIC_ASSERT(sizeof(s390x_vec_op_details_t) == sizeof(ULong))`.
- s390 condition-code tests should exercise each `S390_CC_OP_*` selector, especially signed versus unsigned arithmetic, floating-point/decimal-floating-point conversions, and PFPO selectors.
- Vector instruction tests should verify the serialized operation details reach `s390x_dirtyhelper_vec_op` with correct register, modifier, immediate, and read-only fields.
- EX/special-instruction tests should exercise `last_execute_target`, `guest_IA_rel_base`, preamble sizing, and helper behavior.
- Builds with assemblers lacking the encoded vector instruction mnemonics should still be able to use the `.short`/`.int` macro paths if the implementation includes them correctly.
