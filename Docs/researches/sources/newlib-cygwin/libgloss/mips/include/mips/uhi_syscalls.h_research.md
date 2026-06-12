# Research: sources/newlib-cygwin/libgloss/mips/include/mips/uhi_syscalls.h

## Purpose
Defines UHI syscall operation numbers and the assembly macro used to invoke the UHI trap instruction.

## Important APIs/Data Structures
Defines operation constants such as `__MIPS_UHI_EXIT`, `OPEN`, `CLOSE`, `READ`, `WRITE`, `LSEEK`, `UNLINK`, `FSTAT`, argument query calls, `RAMRANGE`, `LOG`, `ASSERT`, `EXCEPTION`, `PREAD`, `PWRITE`, `LINK`, `BOOTFAIL`, and `BREAK`. `__MIPS_UHI_SYSCALL_NUM` is `1`. `SYSCALL(num)` expands to `sdbbp` when `__MIPS_SDBBP__` is set, otherwise to `syscall`.

## Control Flow
The wrapper macro stringifies the syscall number and selects the instruction form at preprocess time. Runtime wrappers put an operation code in `$25` and use this macro.

## Dependencies
No includes. It depends on toolchain macro `__MIPS_SDBBP__` and on the UHI ABI convention used by callers.

## Integration Points
Included by all UHI syscall wrapper C/assembly files and by `uhi_getargs.S`.

## Risks
Wrong trap instruction selection can make code incompatible with the boot monitor or simulator. Operation numbers are ABI constants and must stay aligned with the UHI service provider.

## Test/Build Signals
Build with and without `__MIPS_SDBBP__` and inspect emitted trap instruction. Runtime checks are simple file I/O and exception forwarding through a UHI-aware simulator.
