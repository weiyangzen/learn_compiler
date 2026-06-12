# Research: sources/newlib-cygwin/newlib/libc/machine/spu/stack_reg_va.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/stack_reg_va.S` implements the SPU-side varargs register spill helper used by assembly stdio wrappers before forwarding variable-argument calls to the PPE.

## Important APIs and Data Structures

- Primary public symbols or entry points: `__stack_reg_va`.
- Assembly or exported labels detected: `__stack_reg_va`, `reg_3`, `reg_4`, `save_regs_1`, `save_regs_2`.
- Important macros: `code_ptr`, `flag`, `inst`, `link`, `offset`, `parms`, `ptr`, `regdec`, `tmp`.
- Direct includes: `c99ppe.h`.

## Control Flow

`__stack_reg_va` first saves high volatile registers, builds a small stack-resident code sequence that spills remaining argument registers, stores `call_stack` and `next_arg` fields for the synthetic `va_list`, copies fixed arguments into the parameter area according to the fixed-argument count, installs the back chain, and returns to the caller with the expanded frame active.

## Dependencies

The file depends on direct includes `c99ppe.h`; the SPU-to-PPE C99 service ABI from `c99ppe.h`.

## Integration Points

This helper is shared by SPU assembly stdio wrappers that must turn register-passed variable arguments into a PPE-facing `va_list` frame.

## Risks

The padded argument layouts and synthetic `va_list` frame must match the CBE ABI and PPE service expectations exactly.

## Test and Build Signals

Source size signal: 170 lines. the relevant target configuration should compile this file and run ABI smoke tests for its exported surface.
