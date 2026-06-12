# Research: sources/valgrind/memcheck/tests/vbit-test/vbits.c

## Purpose
This file implements the V-bit oracle used by vbit-test. It constructs, transforms, compares, and prints undefinedness bit patterns for scalar and vector VEX values.

## Important APIs/Data Structures
The core data type is `vbits_t`, with union storage for 1 through 256-bit values. Public APIs include constructors (`defined_vbits`, `undefined_vbits`, `onehot_vbits`), shape transforms (`truncate_vbits`, `zextend_vbits`, `sextend_vbits`, `concat_vbits`, `upper_vbits`), logical transforms (`or_vbits`, `and_vbits`), shifts, vector lane propagation helpers, exact compare helpers, add/sub propagation, and greater-than lane comparison.

## Control Flow
Most functions switch on `num_bits`, preserve host-endian layout for 128/256-bit values, and abort through `panic` on unsupported shapes. More complex paths compute lane masks, rotate or transpose vector V-bits, narrow 256-bit sources to 128-bit results, and derive exact integer comparison/add/sub undefinedness from possible min/max values.

## Dependencies
It depends on `vbits.h`, `vtest.h`, host endianness helpers, and `memcheck.h` to mark local values defined while computing exact comparison references.

## Integration Points
The arity-specific test drivers call these functions to compute expected V-bit results for the `undef_t` classes assigned in `irops.c`.

## Risks
This is high-risk oracle code: endian handling, lane packing, saturating narrow behavior, and 1-bit storage conventions must match both VEX and Memcheck. Some comments note narrow/saturation behavior is only tested for specific PPC cases.

## Test/Build Signals
Assertions enforce shape assumptions such as matching bit widths and 128-bit vector lane counts. Runtime mismatches in downstream tests indicate either a Memcheck propagation bug or an oracle modeling error here.
