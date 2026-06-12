# Research: sources/rust/src/tools/coverage-dump/src/parser.rs

## Purpose

Implements a minimal byte-slice parser used by coverage-dump to consume ULEB128 encoded payloads and fixed byte ranges.

## Important APIs/Data Structures

`Parser<'a>` owns the remaining `&'a [u8]`. Methods include `new`, `ensure_empty`, `read_n_bytes`, `read_uleb128_u32`, `read_uleb128_usize`, and generic `read_uleb128_u64_and_convert`.

## Control Flow

Each read validates enough bytes or successful conversion before committing the new `rest` slice. ULEB128 parsing uses a temporary slice so parser position is unchanged on parse/conversion failure.

## Dependencies

Depends on `leb128` and `anyhow::ensure`.

## Integration Points

Extended by `llvm_utils` and `covfun` with domain-specific payload readers. It is the shared low-level state machine for `covmap`, `prf_names`, and function mapping decoding.

## Risks

The parser intentionally has little context in its errors. It trusts callers to sequence reads according to LLVM formats; malformed but length-valid data can still produce higher-level panics.

## Test/Build Signals

Signals include `ensure_empty` catching unconsumed payloads and conversion failures when LLVM emits larger-than-expected values for `u32` or `usize` readers.
