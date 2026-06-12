# Research: sources/valgrind/none/tests/s390x/disasm-test/vex.c

## Purpose
`vex.c` wraps LibVEX so the disasm-test program can disassemble one s390x instruction buffer and detect VEX specification-exception decode failures.

## Important APIs/Data Structures
The exported APIs are `vex_init` and `vex_disasm`. Internal state includes the reusable `IRSB *dis_irsb`, `last_vex_string`, the VEX output callback `vex_put_string`, and the fatal callback `vex_exit`.

## Control Flow
`vex_init` initializes LibVEX, installs callbacks, pretends all s390x hardware facilities are present via `s390_host_hwcaps`, and creates an empty IRSB. Each `vex_disasm` call resets temporary VEX allocation, calls `disInstr_S390`, checks for `Dis_StopHere`/`Ijk_NoDecode`, and returns the textual result from `s390_disasm`.

## Dependencies
It depends on LibVEX headers, s390 guest/host definitions, `s390_disasm.h`, and local `main.h` allocation/fatal helpers. It also touches VEX globals such as `vex_initdone` and `last_execute_target`.

## Integration Points
`verify.c` calls `vex_disasm` for every generated instruction. The reset of `last_execute_target` specifically keeps execute-instruction paths from failing due to stale target state.

## Risks
This file deliberately enables all hardware caps, so it tests decoder support rather than real machine facility availability. It relies on VEX internals and global state, which can change across VEX versions.

## Test/Build Signals
Build requires the Valgrind/VEX internal headers. Runtime failures surface through `fatal`, NULL disassembly returns, or specification-exception flags consumed by `verify.c`.
