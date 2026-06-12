# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/cpuset.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/cpuset.h` provides Linux-compatible CPU set macros and inline bitset operations for scheduler affinity APIs.

## Important APIs/Data Structures

`cpu_set_t`, `__cpu_mask`, `CPU_ALLOC`, `CPU_ALLOC_SIZE`, `CPU_ZERO(_S)`, `CPU_SET(_S)`, `CPU_CLR(_S)`, `CPU_ISSET(_S)`, `CPU_COUNT(_S)`, `CPU_AND(_S)`, `CPU_OR(_S)`, `CPU_XOR(_S)`, `CPU_EQUAL(_S)`, plus inline helpers `__cpuset_zero_s`, `__cpuset_set_s`, `__cpuset_clear_s`, `__cpuset_isset_s`, `__cpuset_count_s`, `__cpuset_op_s`, and `__cpuset_equal_s`.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `sys/features.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `cpuset.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `cpuset.h`.
