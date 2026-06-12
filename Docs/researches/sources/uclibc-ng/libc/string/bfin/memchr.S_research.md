# Research: sources/uclibc-ng/libc/string/bfin/memchr.S

## Purpose
This file provides the `bfin assembly implementation for memchr. In libc terms`, `memchr` scans a bounded memory range for the first matching byte and returns a pointer or null; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `_memchr`, `memchr`.
- Preprocessor/assembler helper macros referenced include `LSETUP`, `libc_hidden_def`, `ENTRY`.
- Included interfaces: `sysdep.h`.
- Primary contract: `memchr` scans a bounded memory range for the first matching byte and returns a pointer or null.

## Control Flow
- The scan normalizes the target byte, probes byte/word chunks, and exits on the first match or length exhaustion. The assembly exposes labels such as `.Lbytes`, `.Lbyte_loop_s`, `.Lbyte_loop_e`, `.Lfailed`, `.Lfound` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `sysdep.h` include.

## Integration Points
- Publishes or helps publish the libc `memchr` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `bfin`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `55` lines in the listed source file.
- Build signal is successful assembly for the `bfin target plus exported/hidden symbol resolution for _memchr`, `memchr`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.
