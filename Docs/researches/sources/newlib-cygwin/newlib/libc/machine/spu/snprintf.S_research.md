# Research: sources/newlib-cygwin/newlib/libc/machine/spu/snprintf.S

## Purpose
Implements the SPU assembly varargs shim for `snprintf`, marshalling register arguments into a stack layout that the PPE-side printf service can consume.

## Important APIs/Data Structures
Exports assembly symbol(s) `snprintf`. It uses `__stack_reg_va`, `__send_to_ppe`, fixed-argument counts loaded into `$2`, and service code(s) `SPE_C99_SIGNALCODE`, `SPE_C99_VSNPRINTF`, `SPE_STACK_REGS`.

## Control Flow
The routine saves the caller address, records how many fixed arguments precede the variadic list, calls `__stack_reg_va` to spill register arguments, sends the signal and operation code plus the stack argument block to the PPE, restores the stack pointer and link register, and returns the service result.

## Dependencies
Depends on `c99ppe.h`, SPU register calling conventions, stack-frame size constants such as `SPE_STACK_REGS`, and the host PPE service implementation for formatted I/O.

## Integration Points
Integrates the public `snprintf` libc symbol with the common SPU/PPE formatted-I/O backend rather than implementing parsing or formatting locally.

## Risks
Risks are fixed-argument count mistakes, stack offset drift, lost return address restoration, and varargs ABI mismatches for floating or wide arguments.

## Test/Build Signals
Build signals are successful SPU assembly and relocation of `__stack_reg_va`/`__send_to_ppe`. Runtime signals are formatted I/O tests covering integer, string, floating, width, and error-return cases.
