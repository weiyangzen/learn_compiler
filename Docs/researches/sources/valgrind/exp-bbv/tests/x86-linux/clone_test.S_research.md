# Research: sources/valgrind/exp-bbv/tests/x86-linux/clone_test.S

## Purpose
x86 Linux assembly fixture that creates a cloned thread and produces distinct instruction-count workloads in each thread for exp-bbv multithreaded behavior.

## Important APIs/Data Structures
Exports `_start`, uses Linux `int $0x80` syscall `clone` (`120`) and `exit` (`1`), and reserves a 4096-byte `new_stack` in BSS. Clone flags combine thread, signal-handler, VM, filesystem, and file-table sharing bits.

## Control Flow
The initial thread burns about 1000 cycles, performs `clone`, then branches on the syscall return. Parent executes the thread1 loop, child executes the longer thread2 loop, both run an additional exit delay loop, and both exit through `int $0x80` with different return values.

## Dependencies
Depends on Linux i386 syscall ABI, Valgrind support for raw clone-style thread creation, and static freestanding assembly linkage.

## Integration Points
Built by `x86-linux/Makefile.am` and paired with exp-bbv expected stderr/post files. `filter_bb` may be relevant because thread scheduling can make basic-block numbering nondeterministic.

## Risks
Raw `clone` flags are subtle; missing Valgrind-required sharing flags can change runtime behavior. Thread scheduling changes can alter ordering even if aggregate counts remain intended.

## Test/Build Signals
Passing behavior is successful creation of a second thread, deterministic aggregate BBV output after filtering, and process termination without hanging in the long exit loops.
