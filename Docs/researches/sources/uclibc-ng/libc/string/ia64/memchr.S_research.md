# Research: sources/uclibc-ng/libc/string/ia64/memchr.S

## Purpose
This file provides the `ia64 assembly implementation for memchr. In libc terms`, `memchr` scans a bounded memory range for the first matching byte and returns a pointer or null; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `__memchr`, `memchr`.
- Local macros/constants: `saved_pr`, `saved_lc`, `chr`, `len`, `pos0`, `val`, `tmp`, `chrx8`, `loopcnt`, `str`.
- Preprocessor/assembler helper macros referenced include `saved_pr`, `tmp`, `len`, `ENTRY`, `libc_hidden_def`, `loopcnt`, `chr`, `weak_alias`, `chrx8`, `saved_lc`, `END`, `val`, `pos0`, `str`.
- Included interfaces: `sysdep.h`, `softpipe.h`.
- Primary contract: `memchr` scans a bounded memory range for the first matching byte and returns a pointer or null.

## Control Flow
- The scan normalizes the target byte, probes byte/word chunks, and exits on the first match or length exhaustion. The assembly exposes labels such as `.l1`, `.str_aligned`, `.l2`, `.srchfew`, `.l3`, `.notfound`, `.foundit` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `sysdep.h` include.
- `softpipe.h` include.

## Integration Points
- Publishes or helps publish the libc `memchr` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `ia64`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `130` lines in the listed source file.
- Build signal is successful assembly for the `ia64 target plus exported/hidden symbol resolution for __memchr`, `memchr`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.
