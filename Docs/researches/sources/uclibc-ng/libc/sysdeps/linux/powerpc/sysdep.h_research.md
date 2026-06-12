# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/sysdep.h

## Purpose
Defines architecture syscall ABI glue: syscall-number mapping, inline or assembly syscall invocation, errno/error detection, and assembler entry helpers. The file also publishes AT_HWCAP feature masks such as FPU, Altivec, VSX, BookE, and ISA generation flags that must match kernel cputable definitions.

## Important APIs/Data Structures
Detected preprocessor definitions: `PPC_FEATURE_32`, `PPC_FEATURE_64`, `PPC_FEATURE_601_INSTR`, `PPC_FEATURE_HAS_ALTIVEC`, `PPC_FEATURE_HAS_FPU`, `PPC_FEATURE_HAS_MMU`, `PPC_FEATURE_HAS_4xxMAC`, `PPC_FEATURE_UNIFIED_CACHE`, `PPC_FEATURE_HAS_SPE`, `PPC_FEATURE_HAS_EFP_SINGLE`, `PPC_FEATURE_HAS_EFP_DOUBLE`, `PPC_FEATURE_NO_TB`, `PPC_FEATURE_POWER4`, `PPC_FEATURE_POWER5`, `PPC_FEATURE_POWER5_PLUS`, `PPC_FEATURE_CELL_BE`, `PPC_FEATURE_BOOKE`, `PPC_FEATURE_SMT`, `plus 143 more. Direct includes: common/sysdep.h`, `sys/syscall.h. Callable symbols or assembly labels: name`.

## Control Flow
Wrappers load the syscall number, place arguments in ABI registers, trap into the kernel, test for the architecture negative-error range, and either return the raw result or branch to errno handling.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros, Linux syscall number headers, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Consumed by generated syscall wrappers, hand-written assembly stubs, and inline syscall users throughout libc.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
