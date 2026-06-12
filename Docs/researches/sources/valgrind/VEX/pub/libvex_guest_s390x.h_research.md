# Research: sources/valgrind/VEX/pub/libvex_guest_s390x.h

## Purpose
`libvex_guest_s390x.h` defines LibVEX's public s390x guest CPU state layout, initialization API, and aliases for dedicated link, stack, and frame registers.

## Important APIs/data structures
`VexGuestS390XState` contains access registers `guest_a0` through `guest_a15`, vector registers `guest_v0` through `guest_v31` with FPRs mapped to the first doublewords of `v0` through `v15`, general-purpose registers `guest_r0` through `guest_r15`, miscellaneous state `guest_counter`, `guest_fpc`, and `guest_IA`, syscall pseudo-register `guest_SYSNO`, lazy condition-code fields, common pseudo-registers `guest_NRADDR`, `guest_CMSTART`, `guest_CMLEN`, `guest_EMNOTE`, event-check fields, and padding to force 16-byte alignment.

The public function is `LibVEX_GuestS390X_initialise`. Register aliases map `guest_LR` to `guest_r14`, `guest_SP` to `guest_r15`, and `guest_FP` to `guest_r11`.

## Control flow
Generated code uses fixed offsets in this state. Condition code calculation uses the four-word thunk rather than a single native condition-code field. Vector/FPR aliasing follows the architectural overlap: the implementation maps FPRs into vector-register storage, but comments warn that partial updates may be architecturally unpredictable even if this model keeps halves independent.

## Dependencies
The header includes `libvex_basictypes.h`. It integrates with s390x model and hardware capability macros in `libvex.h` and with emulation notes from `libvex_emnote.h` via the `guest_EMNOTE` field.

## Integration points
This layout is selected for `VexArchS390X`. `VexGuestLayout` can use the aliases for LR/SP/FP and `guest_IA` for instruction address. Facility-related translation failures use the s390x `VexEmNote` values when hardware capability bits do not permit an instruction.

## Risks
Vector/FPR overlap must stay consistent with translator assumptions. s390x hardware capability encoding includes both model bits and facility bits, so wrong configuration can expose unavailable instructions. Event-check fields appear near the end of the struct rather than at the beginning as in many other guests, so generic assumptions about offsets would be unsafe.

## Test/build signals
The `_Static_assert` verifies 16-byte total size alignment. Runtime signals include initialization, alias correctness for LR/SP/FP, condition-code thunk tests, vector/FPR overlap tests, and facility-gated instruction tests that produce expected s390x emulation failures.
