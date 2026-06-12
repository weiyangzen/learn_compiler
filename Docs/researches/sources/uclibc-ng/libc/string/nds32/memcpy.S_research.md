# Research: sources/uclibc-ng/libc/string/nds32/memcpy.S

## Purpose
NDS32 optimized `memcpy` with cache-line, word, unaligned-word, and byte copy paths.

## Important APIs/Data Structures
Weak `memcpy symbol via ENTRY(memcpy) and libc_hidden_def(memcpy); uses $r0 destination/return`, `$r1 source`, `$r2 length`, `and temporaries $r3-$r5`.

## Control Flow
It exits for same source/destination or zero length, aligns destination with bytes, handles unaligned source words where needed, copies cache-line-sized groups for large aligned ranges, then drains word and byte tails.

## Dependencies
Depends on `<features.h>`/`<sysdep.h>` as included and on NDS32 assembler syntax, including weak symbol handling.

## Integration Points
Selected as the NDS32 architecture-specific libc `memcpy` implementation.

## Risks
Risks include weak-symbol resolution, alignment handling, and ensuring cache-line loops preserve exact byte counts for tails.

## Test/Build Signals
Assemble for NDS32 and run `memcpy` tests across zero size, identical pointers for memcpy, all alignments, cache-line boundaries, and byte tails.
