# Research: sources/valgrind/VEX/pub/libvex_s390x_common.h

## Purpose

`libvex_s390x_common.h` provides public s390x constants shared between C and assembler code. It defines VEX's dedicated register assignments, dispatcher stack-frame offsets, s390x extension identifiers, and the count of general-purpose register arguments.

## Important APIs and Data Structures

- Dedicated register macros identify the return-value register, translation-chain scratch register, guest-state pointer, link register, and stack pointer.
- `S390_OFFSET_SAVED_R2`, `S390_OFFSET_SAVED_FPC_V`, and `S390_INNERLOOP_FRAME_SIZE` describe the dispatcher frame layout used around the inner loop.
- `S390_EXT_ID_NBITS` and `S390_EXT_*` constants encode s390 extension IDs in the low bits of the guest syscall pseudo-register.
- `S390_NUM_GPRPARMS` declares how many arguments can be passed in GPRs.

## Control Flow

There is no executable control flow. The dispatcher and generated/assembly code include these constants so they can agree on where live registers and control values are stored while entering, leaving, or extending translated code.

## Dependencies

The file intentionally avoids C-specific constructs because it may be included by assembler. It depends on the s390x ABI conventions documented in comments and on the dispatcher saving eight FPRs plus selected GPR/FPC state at fixed offsets.

## Integration Points

The constants integrate the s390x front end, back end, dispatcher assembly, helper-call ABI, and extension dispatch. The extension IDs are consumed where pseudo-syscall/extension requests are encoded and decoded.

## Risks

Changing register numbers or frame offsets without updating assembly and dispatcher code will corrupt live state. Extension IDs are a wire format inside guest state; collisions or width changes can dispatch the wrong extension. The frame-size calculation must remain ABI-compatible for helper calls from client code.

## Test and Build Signals

Signals include assembler and C compilation on s390x, successful dispatcher entry/exit, correct helper-call argument passing, no guest-state pointer corruption, and targeted tests for s390 extension instructions that route through the extension ID mechanism.
