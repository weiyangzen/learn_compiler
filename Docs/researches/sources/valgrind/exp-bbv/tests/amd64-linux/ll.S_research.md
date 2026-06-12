# Research: sources/valgrind/exp-bbv/tests/amd64-linux/ll.S

## Purpose
This amd64 assembly program is a deterministic Linux-logo-style workload used by exp-bbv tests. It exercises a larger instruction mix while avoiding nondeterministic system calls and `/proc` reads.

## Important APIs/data structures
The file includes `logo.include` and `logo.lzss_new`, defines syscall constants, offsets for `uname` and `sysinfo`-like buffers, and implements helper routines `find_string`, `strcat`, `center_and_print`, `write_stdout`, and `num_to_ascii`. Static data includes fixed CPU info text, uname-like fields, sysinfo-like RAM data, compressed logo bytes, and output/text buffers.

## Control flow
`_start` decompresses the logo into `out_buffer`, writes it, builds and centers a fixed version line, parses the static `disk_buffer` to count processors and extract MHz, model name, RAM, and bogomips, writes a host line, resets terminal colors, and exits through a raw syscall. Former `uname`, `sysinfo`, and `/proc/cpuinfo` syscalls are commented out and replaced with deterministic data.

## Dependencies
It depends on amd64 Linux syscall ABI, GNU assembler include handling, and the shared logo include/data files distributed by the parent test directory. It is assembled and linked freestanding.

## Integration points
The `amd64-linux/Makefile.am` conditionally builds this test when the compiler supports `-Xassembler`. It provides stdout and postprocessing coverage for exp-bbv with a realistic, longer assembly program.

## Risks
The code uses many 32-bit register/address idioms inside amd64 assembly and relies on fixed absolute labels. It can break under PIE or unsupported assembler modes. Because output is deterministic by embedded data, changes to logo assets or text buffers require expected-output updates.

## Test/build signals
Pass signals include deterministic stdout matching `ll.stdout.exp`, postprocessed BBV output matching `ll.post.exp`, and stderr matching filtered expectations. Build failures often indicate missing shared include files or unsupported assembler flag forwarding.
