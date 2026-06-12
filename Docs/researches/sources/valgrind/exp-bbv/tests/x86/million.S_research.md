# Research: sources/valgrind/exp-bbv/tests/x86/million.S

## Purpose
x86 freestanding assembly fixture calibrated to one million instructions for exp-bbv baseline testing.

## Important APIs/Data Structures
Exports `_start`, uses `%ecx` as loop counter, and exits through OS-specific raw syscall code. The program includes an initial `xor %ecx,%ecx` padding instruction.

## Control Flow
The counter is loaded with `499997`, decremented and branch-tested until zero, then the program prepares syscall number `1` and exits with status zero using the configured OS trap convention.

## Dependencies
Depends on GNU x86 assembler preprocessing, 32-bit syscall ABIs for supported OSes, and static freestanding linkage.

## Integration Points
Built as `million` by `x86/Makefile.am` and validated by exp-bbv expected post output.

## Risks
Instruction count depends on the exact padding, loop count, and exit sequence. Platform macro mistakes can select the wrong interrupt path.

## Test/Build Signals
Expected signal is silent zero exit and exp-bbv totals matching `1 + 1 + 499997*2 + 4`.
