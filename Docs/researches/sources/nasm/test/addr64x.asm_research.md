# Research: sources/nasm/test/addr64x.asm

## Purpose
`addr64x.asm` tests 64-bit addressing encodings and displacement-size selection under multiple optimization levels.

## Important APIs/Data Structures
The fixture uses `bits 64` and memory operands involving `[rax]`, `[byte rsp+/-imm]`, `[rsp+/-imm]`, `[rsp+56]`, `[rsi]`, byte stores, and immediate character values. Metadata defines `O0`, `O1`, and `Ox` variants.

## Control Flow
There is no branch control flow; the instruction stream is a sequence of loads and stores intended to exercise ModRM/SIB/displacement encoding decisions.

## Dependencies
It depends on NASM x86-64 encoder logic, optimization passes that shrink or preserve displacement encodings, and flat binary output.

## Integration Points
`performtest.pl` assembles the fixture three times with different optimization flags and compares `addr64.bin` plus diagnostics.

## Risks
Encoding optimizations can intentionally change byte-size displacement choices. The explicit `byte` qualifiers are important regression anchors and should not be removed casually.

## Test/Build Signals
Passing signals are expected binaries for `-O0`, `-O1`, and `-Ox`, proving the encoder and optimizer agree with the golden cases.
