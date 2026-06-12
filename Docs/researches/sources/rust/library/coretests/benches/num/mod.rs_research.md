# Research: sources/rust/library/coretests/benches/num/mod.rs

## Purpose

Coordinates numeric benchmarks and directly benchmarks integer parsing from strings and radix-specific parsing.

## Important APIs and Data Structures

Important modules are `dec2flt`, `flt2dec`, `int_bits`, `int_log`, `int_pow`, and `int_sqrt`. Important local data and macros are `ASCII_NUMBERS`, `from_str_bench!`, and `from_str_radix_bench!`.

## Control Flow

The parsing macros generate benches for unsigned and signed integer types. Each benchmark cycles the mixed valid/invalid `ASCII_NUMBERS` list, takes 5,000 strings, parses with either `FromStr` or `from_str_radix`, filters successful results, and returns the maximum.

## Dependencies

Depends on `std::str::FromStr`, `test::{Bencher, black_box}`, integer parsing APIs, and child numeric benchmark modules.

## Integration Points

Loaded by `benches/lib.rs` as `mod num;`. It is the aggregation point for numeric parsing, float conversion, bit, log, power, and square-root benchmarks.

## Risks

Invalid strings are intentionally present, so parse error overhead is part of the signal. Only types through 64-bit integers are covered in this file's parsing macros.

## Test and Build Signals

Build signal is successful child module compilation and macro expansion. Runtime signal is benchmark discovery for all integer type/radix combinations and child numeric benches.
